# Design: an OpenShift cluster layout for production

`OpenShift` · `System design` · `Beginner`

You want to run important apps on OpenShift. How many servers do you need, and what does each one do?

This page explains the three kinds of nodes, the four common cluster sizes, and what happens when a node fails.

![Animated: an OpenShift cluster with three control plane, three infra and three worker nodes. A request passes the load balancer and a router to a Pod. With one control plane node down all works, with two down no changes are possible](../images/openshift-layout-animated.svg)

*The picture moves by itself. All steps are listed at the bottom.*

> The names `master-1`, `infra-1` and `worker-1` are examples. The page is for OpenShift 4.x clusters that you install yourself. In ROSA and ARO, parts of this are done for you.

## New to this? Words to know first

| Word | Meaning |
|---|---|
| **Node** | A server in the cluster |
| **Control plane** | The nodes that manage the cluster. `oc get nodes` shows them as `control-plane,master` |
| **etcd** | The database of the cluster. Every setting is stored there |
| **Majority (quorum)** | More than half. etcd saves a change only when more than half of its members agree |
| **Router** | Receives the requests of the users, and sends them to the right app |
| **MachineSet** | Creates and replaces nodes of the same kind, for example 3 workers |

## The three kinds of nodes

| Kind | What runs there | How many |
|---|---|---|
| **Control plane** | API, etcd, scheduler, controllers | 3 |
| **Infra** | Router, image registry, monitoring, logging | 3, if you use them |
| **Worker** | Your apps | 2 or more. 3 is better, one for each zone |

### Why separate them?

- **An app that uses too much memory** can't disturb the router or the API.
- **You can choose the size** for each job: monitoring needs a lot of memory, for example.
- **Cost:** infra nodes that run **only** the allowed shared services don't need an OpenShift subscription. As soon as another app runs there, they do.

### Why 3 control plane nodes, and not 2?

etcd needs a majority to save anything:

| Members | Majority | May fail |
|---|---|---|
| 1 | 1 | 0 |
| 2 | 2 | **0** |
| 3 | 2 | **1** |
| 5 | 3 | 2 |

Two members are no safer than one: if one fails, there's no majority. **3 is the normal number.**

## Which cluster size do you need?

![Diagram: single node, compact three-node, standard, and standard with infra nodes, with what each one protects and where it is used](../images/openshift-cluster-sizes.svg)

| Size | Nodes | Good for | Remember |
|---|---|---|---|
| **Single node** | 1 | Edge sites, tests | If the node is down, everything is down |
| **Compact** | 3, each does everything | Small sites | Apps and the control plane share the same servers |
| **Standard** | 3 control plane + 2 or more workers | Most clusters | Router and monitoring run on the workers |
| **With infra** | 3 control plane + 3 infra + workers | Bigger production clusters | More servers to look after |

**Not sure? Start with the standard size.** You can add infra nodes later without installing again.

## How big should the nodes be?

The smallest size for a standard installation on x86 servers:

| Node | vCPU | Memory | Disk |
|---|---|---|---|
| Control plane | 4 | 16 GB | 100 GB |
| Worker | 2 | 8 GB | 100 GB |

These are the minimum to install, not a recommendation for production. The control plane must grow with the cluster. Red Hat's tested values:

| Workers | Control plane CPU | Control plane memory |
|---|---|---|
| Up to 24 | 4 cores | 16 GB |
| Up to 120 | 8 cores | 32 GB |

**Keep the control plane below 60%.** If one of the three fails, the other two take over its work.

**etcd needs a fast disk.** Use SSD or NVMe. A slow disk makes the whole cluster slow.

## What happens when a node fails?

| What fails | Apps | Can you change something? |
|---|---|---|
| 1 worker | Its Pods start on other workers, if there's room | Yes |
| 1 infra node | The router on another infra node takes the traffic | Yes |
| 1 control plane node | Keep running | Yes. 2 of 3 is a majority |
| 2 control plane nodes | Keep running for now | **No.** New Pods can't start, and failed ones aren't replaced |

With two control plane nodes down, the cluster looks healthy to users, but it can't repair itself any more. **This is an emergency.** The way back may be a restore from an etcd backup.

## Put the nodes in different places

| Where you run | Do this |
|---|---|
| **Cloud** | One control plane node, one infra node and one worker in each of 3 zones |
| **VMware or another virtualization** | Keep the 3 control plane VMs on 3 different hosts (anti-affinity rule) |
| **Own servers** | Different racks, with different power and network |

Three control plane VMs on **one** host are a single point of failure.

**Don't stretch one cluster over cities that are far apart.** etcd needs a fast network between its members. Use one cluster for each place instead.

## Basic syntax

### Create an infra node

In a cloud, you normally create a MachineSet for infra nodes. For existing nodes, a label is enough:

```bash
oc label node <node> node-role.kubernetes.io/infra=
oc adm taint node <node> node-role.kubernetes.io/infra=reserved:NoSchedule
```

| Part | What it means |
|---|---|
| `node-role.kubernetes.io/infra=` | The label. The value after `=` is empty on purpose |
| `taint` | Keeps other Pods away from this node |
| `reserved` | The value of the taint. A Pod that may run here must name it |
| `NoSchedule` | New Pods without permission don't start here. Running ones stay |

### Move the router there

```yaml
apiVersion: operator.openshift.io/v1
kind: IngressController
metadata:
  name: default
  namespace: openshift-ingress-operator
spec:
  nodePlacement:
    nodeSelector:
      matchLabels:
        node-role.kubernetes.io/infra: ""
    tolerations:
      - key: node-role.kubernetes.io/infra
        operator: Equal
        value: reserved
        effect: NoSchedule
```

| Line | What it means |
|---|---|
| `kind: IngressController` | The settings of the router |
| `nodePlacement` | Where the router Pods may run |
| `nodeSelector` | Only on nodes with the infra label |
| `tolerations` | The permission to run there although the node has a taint |

This object already exists in your cluster. Add the `nodePlacement` part with `oc edit ingresscontroller default -n openshift-ingress-operator`. Don't replace the whole object, or you lose other settings.

Label at least 2 infra nodes **before** you move the router. If no node matches, the new router Pods stay Pending.

## Before you go live

- [ ] 3 control plane nodes, in 3 different zones, racks or hosts
- [ ] At least 2 router Pods on different nodes
- [ ] Load balancers in front of the API and the routers that aren't a single point of failure
- [ ] Workers have room for one failed node
- [ ] etcd is on a fast disk
- [ ] etcd is backed up regularly, and the copy is stored **outside** the cluster
- [ ] Somebody has tried the restore

## Try it yourself

These commands only read, so they change nothing. Use a cluster where you're allowed to look at the nodes.

### 1. Which kinds of nodes do I have?

```bash
oc get nodes
```

Look at the `ROLES` column: `control-plane,master`, `worker` or `infra`.

### 2. Are they in different zones?

```bash
oc get nodes -L topology.kubernetes.io/zone
```

An empty column means that the nodes have no zone label. That's common outside the cloud.

### 3. Where do the routers run?

```bash
oc get pods -n openshift-ingress -o wide
```

Are they on different nodes?

### 4. Is etcd healthy?

```bash
oc get clusteroperator etcd
oc get pods -n openshift-etcd -l app=etcd
```

A healthy cluster shows `AVAILABLE True` and `DEGRADED False`, and one etcd Pod for each control plane node.

### 5. How busy are the nodes?

```bash
oc adm top nodes
```

Is the control plane below 60%?

### 6. Draw it

Draw your cluster like the first picture on this page. Then cross out one node after the other, and ask: what still works?

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                      AN OPENSHIFT CLUSTER FOR PRODUCTION
================================================================================

[ 1. CHOOSE THE SIZE ]
======================
Purpose: How important is it, and how big?

  A NEW CLUSTER IS NEEDED
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Test or Edge Site?                                                        │
│    - Single node.                                                            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Small Site?                                                               │
│    - Compact: 3 nodes, each does everything.                                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Most Clusters?                                                            │
│    - Standard: 3 control plane nodes and workers.                            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Bigger Production?                                                        │
│    - Add 3 infra nodes.                                                      │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. A USER REQUEST ]
=====================
Purpose: From outside to the app.

  A USER OPENS THE APP
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Load Balancer                                                             │
│    - Sends the request to a router.                                          │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Router                                                                    │
│    - Runs on an infra node, or on a worker.                                  │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Worker Node                                                               │
│    - The Pod answers.                                                        │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. A CONTROL PLANE NODE FAILS ]
=================================
Purpose: Count the etcd majority.

  CHECK THE NODES
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. How Many Are Left?                                                        │
│      3 of 3 : healthy                                                        │
│      2 of 3 : works, but repair it soon                                      │
│      1 of 3 : apps run, no changes possible. Emergency                       │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. Why isn't a cluster with 2 control plane nodes safer than one with 1?</summary>

With 2 etcd members, the majority is 2. If one fails, nothing can be saved any more.
</details>

<details><summary>2. Two of three control plane nodes are down. Do users notice?</summary>

Not at once. Running apps continue. But a Pod that crashes together with its node isn't replaced, and you can't change anything.
</details>

<details><summary>3. You start your own app on an infra node. What changes?</summary>

It can disturb the router or monitoring, and the node now needs a subscription.
</details>

## Remember this

- **Control plane** manages, **infra** shares, **workers** run your apps.
- Always **3** control plane nodes in production: one may fail.
- Start with the standard size. Add infra nodes when you grow.
- Three VMs on one host are still **one** point of failure.
- A backup you never tried to restore isn't a backup yet.

## Read more

- [Control plane node sizing](https://docs.redhat.com/en/documentation/red_hat_openshift/4.22/plan-master_node_sizing)
- [Creating infrastructure machine sets](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/machine_management/creating-infrastructure-machinesets)
- [Installing on any platform: requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/installing_on_any_platform/installing-platform-agnostic)
- [OpenShift words](https://github.com/gowshick-subramanian-infra/platform-engineering-notes/blob/main/openshift/glossary.md)
