# Design: a web app that survives a zone failure

`Kubernetes` · `OpenShift` · `System design` · `Beginner`

Your web app runs in Kubernetes. One day a whole zone loses power. Do your users notice?

With the right design, only for a short moment. This page builds that design with a few settings. It works the same in Kubernetes and OpenShift.

![Animated: a web app has one Pod in each of three zones. Zone C fails, its traffic stops after about a minute, two Pods do the work, and a new Pod starts in a healthy zone](../images/zone-failure-animated.svg)

*The picture moves by itself. All steps are listed at the bottom.*

> The names `web-1` to `web-4` are made up. The times are for default settings, and can be different in your cluster.

## New to this? Words to know first

| Word | Meaning |
|---|---|
| **Zone** | One or more data centres with their own power and network. A cloud Region has several zones |
| **High availability** | The app keeps working when one part fails |
| **Replica** | One of several equal Pods |
| **Spread** | Put the Pods in different places, not all on one node |
| **Drain** | Empty a node before maintenance. Its Pods start again on other nodes |
| **Single point of failure** | A part that exists only once. If it fails, everything stops |

## What do we want?

| Question | Our answer |
|---|---|
| What may fail? | One Pod, one node or one zone |
| How long may it hurt? | A minute or so, and only for some requests |
| What about maintenance? | No break at all |
| What about more users? | More Pods start by themselves |

## The design

| Part | What we choose | Why |
|---|---|---|
| **Zones** | 3 | If one fails, two thirds are left |
| **Nodes** | At least one in each zone | A Pod needs a node in that zone |
| **Pods** | 3 or more, spread over the zones | No zone holds them all |
| **Load balancer** | One that uses all three zones | It must not be the single point of failure |
| **Ingress or router Pods** | At least 2, in different zones | Same reason |
| **Database** | A main one and a standby in another zone | See [Data is the hard part](#data-is-the-hard-part) |

## What can go wrong, and what helps?

![Diagram: six problems and the setting that helps: replicas, topology spread, disruption budget, readiness probe, rolling update and autoscaler](../images/availability-settings.svg)

**Each setting solves one problem.** Three replicas alone don't help if all three run on the node that fails.

## What happens when a zone fails?

| Time | What happens | Users see |
|---|---|---|
| 0 | Zone C is gone. Kubernetes doesn't know it yet | About one in three requests fails |
| After about 1 minute | The node is marked `NotReady`, and its Pods get no more traffic | All requests work again |
| About 5 minutes later | The Pods of that node are given up, and new ones start in the healthy zones | Nothing |
| The zone is back | New Pods can go there again. **Running Pods aren't moved back** | Nothing |

A load balancer or Ingress that checks the Pods itself may notice the problem earlier.

**Why wait 5 minutes?** The node may only have a short network problem. Moving everything at once would cause more trouble than waiting.

## Basic syntax

### Spread the Pods

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        app: web
    matchLabelKeys:
      - pod-template-hash
```

| Line | What it means |
|---|---|
| `maxSkew: 1` | One zone may have at most 1 Pod more than another |
| `topologyKey: topology.kubernetes.io/zone` | Spread over **zones**. Use `kubernetes.io/hostname` to spread over nodes |
| `whenUnsatisfiable: ScheduleAnyway` | If that isn't possible, start the Pod anyway |
| `labelSelector` | Which Pods to count. It must match the labels of your Pods |
| `matchLabelKeys: pod-template-hash` | During an update, count only the Pods of the **new** version. Without it, the old Pods are counted too, and the new ones can end up on the same node |

**`ScheduleAnyway` or `DoNotSchedule`?** This is an important choice:

| | `ScheduleAnyway` | `DoNotSchedule` |
|---|---|---|
| **The rule is** | A wish | Strict |
| **A zone is gone** | The new Pod starts in another zone | The new Pod can stay `Pending`, because the healthy zones would get too many |
| **Good for** | Most web apps | Apps that must never be uneven |

This is the message when the rule is too strict:

```text
0/3 nodes are available: 1 node(s) were unschedulable, 2 node(s) didn't match pod topology spread constraints.
```

### Protect the Pods during maintenance

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

| Line | What it means |
|---|---|
| `kind: PodDisruptionBudget` | A rule for planned work, such as a node drain or a cluster upgrade |
| `minAvailable: 2` | At least 2 Pods must stay available |
| `selector` | Which Pods the rule is for |

**Don't set it to the same number as your replicas.** With 3 of 3, no Pod may ever be moved, and the drain waits forever.

It can't prevent a power failure. It's only for planned work.

### Add Pods when more users arrive

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

| Line | What it means |
|---|---|
| `scaleTargetRef` | Which Deployment to change |
| `minReplicas: 3` | Never fewer than 3, one for each zone |
| `maxReplicas: 10` | Never more than 10, so the cost has a limit |
| `averageUtilization: 70` | Add Pods when they use more than 70% of their **CPU request** on average |

It needs metrics-server (OpenShift has metrics built in) and a CPU request on the container. Once you use an autoscaler, remove `replicas` from the Deployment. If you don't, each `kubectl apply` sets the number back.

## Leave spare room

When one of three zones is gone, the other two do **all** the work:

```text
Normal day:   3 zones, each does 33% of the work
Zone C fails: 2 zones, each does 50% of the work
```

So each zone must be able to do half of the work, not a third. In practice: **don't use more than about two thirds of your nodes** on a normal day.

An autoscaler can also start new nodes, but that takes minutes, and many others may want servers in the same zone at that moment.

## Data is the hard part

Web Pods are easy, because each one is the same. Data isn't:

| Problem | What to do |
|---|---|
| Sessions or files are stored inside a Pod | Move them out: to a database, a cache or object storage |
| The database runs in one zone | Use a standby in another zone that takes over |
| A cloud disk belongs to one zone, for example Amazon EBS | A Pod with that disk can't start in another zone. Let the database copy its data instead |

## What this design doesn't solve

| Problem | You need |
|---|---|
| The whole Region fails | A second Region, and a plan to switch to it (disaster recovery) |
| Somebody deletes the data | Backups |
| A bug is in every Pod | Tests, and a way to [go back](https://github.com/gowshick-subramanian-infra/platform-engineering-notes/blob/main/kubernetes/production-issues/rolling-update-failure.md) |

## Try it yourself

Use a practice cluster with at least 3 worker nodes, never one at work. In OpenShift, use `oc` in place of `kubectl`, and `oc adm drain`, `oc adm cordon` and `oc adm uncordon` for the nodes.

### 1. See your zones

```bash
kubectl get nodes -L topology.kubernetes.io/zone
```

Cloud clusters have zones already. In a home lab, the last column is empty, so give each worker its own pretend zone:

```bash
kubectl label node <worker-1> topology.kubernetes.io/zone=zone-a
kubectl label node <worker-2> topology.kubernetes.io/zone=zone-b
kubectl label node <worker-3> topology.kubernetes.io/zone=zone-c
```

### 2. Start the app

Save this as `web.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    metadata:
      labels:
        app: web
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: web
          matchLabelKeys:
            - pod-template-hash
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: web
          matchLabelKeys:
            - pod-template-hash
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.28
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /
              port: 8080
            periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

```bash
kubectl create namespace ha-lab
kubectl apply -f web.yaml -n ha-lab
kubectl get pods -n ha-lab -o wide
```

Each Pod runs on a different node:

```text
NAME                   READY   STATUS    NODE
web-5f985d6b59-jdgs9   1/1     Running   worker-1
web-5f985d6b59-kts66   1/1     Running   worker-2
web-5f985d6b59-nj799   1/1     Running   worker-3
```

### 3. Look at the budget

```bash
kubectl get poddisruptionbudget -n ha-lab
```

```text
NAME   MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS
web    2               N/A               1
```

`ALLOWED DISRUPTIONS 1` means: one Pod may be moved now.

### 4. Empty a node

`drain` moves **all** apps away from that node, so do this only in a practice cluster:

```bash
kubectl drain <worker-3> --ignore-daemonsets
kubectl get pods -n ha-lab -o wide
```

There are 3 Pods again, now on two nodes. If `drain` stops because other Pods use `emptyDir` data or have no controller, read the message before you add any option.

### 5. Bring the node back

```bash
kubectl uncordon <worker-3>
kubectl get pods -n ha-lab -o wide
```

The Pods stay where they are. To spread them again:

```bash
kubectl rollout restart deployment/web -n ha-lab
kubectl rollout status deployment/web -n ha-lab
kubectl get pods -n ha-lab -o wide
```

Now there's one Pod on each node again.

### 6. Clean up

```bash
kubectl delete namespace ha-lab
```

Did you add pretend zones? Remove them from each worker:

```bash
kubectl label node <worker-1> topology.kubernetes.io/zone-
```

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                     A WEB APP THAT SURVIVES A ZONE FAILURE
================================================================================

[ 1. THE DESIGN ]
=================
Purpose: No part exists only once.

  PLAN THE APP
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. 3 Zones                                                                   │
│    - At least one node in each zone.                                         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. 3 or More Pods                                                            │
│    - Spread them with topologySpreadConstraints.                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Protection                                                                │
│      Maintenance : PodDisruptionBudget                                       │
│      Bad release : rolling update and readiness probe                        │
│      More users  : HorizontalPodAutoscaler                                   │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. A ZONE FAILS ]
===================
Purpose: What Kubernetes does by itself.

  ZONE C HAS NO POWER
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. At Once                                                                   │
│    - Some requests fail.                                                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. After About 1 Minute                                                      │
│    - The node is NotReady. Its Pods get no more traffic.                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. About 5 Minutes Later                                                     │
│    - New Pods start in the healthy zones.                                    │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. AFTERWARDS ]
=================
Purpose: Back to normal.

  ZONE C IS BACK
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Spread Again                                                              │
│    - Running Pods stay where they are.                                       │
│    - kubectl rollout restart deployment/<name>                               │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. You have 3 replicas, all on one node. Is the app highly available?</summary>

No. If that node fails, all three Pods are gone. Spread them over nodes and zones.
</details>

<details><summary>2. Does a PodDisruptionBudget help when a zone loses power?</summary>

No. It's only for planned work, such as a drain. For a power failure you need Pods in other zones.
</details>

<details><summary>3. All three zones are 90% full. One fails. What happens?</summary>

The other two can't take all the work. The app gets slow, and some Pods may stay Pending. Leave spare room.
</details>

## Remember this

- Replicas alone aren't enough. **Spread them.**
- A failed zone is noticed after about **a minute**. New Pods start about **5 minutes** later.
- A budget protects against **planned** work, not failures.
- Two zones must be able to do the work of three.
- Look for the part that exists only **once**.

## Read more

- [Pod topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- [Pod disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Running in multiple zones](https://kubernetes.io/docs/setup/best-practices/multiple-zones/)
