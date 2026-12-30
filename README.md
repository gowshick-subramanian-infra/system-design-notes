# System design learning notes

My learning notes on system design with Kubernetes and OpenShift.

I collect one design at a time: how the parts fit together, why you'd choose one option over another, and what happens when something fails.

The wording is simple, with a picture for every design. I'll add more as I go.

## Designs

### Kubernetes

| Design | Level | What you'll learn |
|---|---|---|
| [A web app that survives a zone failure](kubernetes/highly-available-web-app.md) | Beginner | How to spread Pods, protect them during maintenance, and add more when users arrive |

### OpenShift

| Design | Level | What you'll learn |
|---|---|---|
| [A production cluster layout](openshift/production-cluster-layout.md) | Beginner | What control plane, infra and worker nodes do, how many you need, and what happens when one fails |

## Six questions to ask in every design

| Question | Example answer |
|---|---|
| **1. What must it do?** | Customers can order, day and night |
| **2. How much?** | 200 requests a second, five times more on sale days |
| **3. What may fail?** | One node or one zone, without customers noticing |
| **4. How long may it be down, and how much data may be lost?** | 15 minutes, and 1 minute of data |
| **5. Who may do what?** | Only the payment service may reach the payment database |
| **6. What may it cost?** | A second Region costs money every day, even when nothing happens |

There's no perfect design. A better answer to one question often makes another one worse: more safety usually costs more money.

## Folders

| Folder | What's in it |
|---|---|
| `kubernetes` | Designs for any Kubernetes cluster. Most of them also work in OpenShift |
| `openshift` | Designs that use OpenShift features |

The examples are simplified, and the companies, names and numbers in them are made up.

## Related

- [platform-engineering-notes](https://github.com/gowshick-subramanian-infra/platform-engineering-notes): concepts, how-to pages and production issues
- [kubernetes-command-handbook](https://github.com/gowshick-subramanian-infra/kubernetes-command-handbook): everyday `kubectl` commands
- [openshift-command-handbook](https://github.com/gowshick-subramanian-infra/openshift-command-handbook): everyday `oc` commands

Found a mistake? Open an issue. These are personal notes, not official documentation.
