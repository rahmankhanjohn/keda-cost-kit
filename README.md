# keda-cost-kit

[![CI](https://github.com/rahmankhanjohn/keda-cost-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/rahmankhanjohn/keda-cost-kit/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![KEDA](https://img.shields.io/badge/KEDA-v2-007ec6)](https://keda.sh)
[![OpenCost](https://img.shields.io/badge/OpenCost-ready-7B42BC)](https://opencost.io)

**Ready-made recipes to autoscale Kubernetes workloads on *cost*, not just CPU.**

KEDA scales on metrics. OpenCost tells you what metrics cost. This kit glues them together:
copy-paste `ScaledObject` recipes, a Grafana dashboard, and FinOps guardrail patterns so a
namespace stops burning money the moment its spend ceiling is hit.

**This repo is the cookbook.** The engine — the Go gRPC external scaler that serves
USD/hour as a KEDA metric — lives in [keda-cost-scaler](https://github.com/rahmankhanjohn/keda-cost-scaler).
This kit ships its deployment manifest and everything you wire on top of it.

| | [keda-cost-scaler](https://github.com/rahmankhanjohn/keda-cost-scaler) (engine) | This kit (cookbook) |
|---|---|---|
| What it is | gRPC external scaler binary — deploy it | Recipes, dashboard, guardrails — copy them |
| Contains | Go source, config reference | Runnable YAML + dashboard JSON |
| Rule of thumb | Always deployed once | One file per scaling pattern |

Part of the [OpenCost](https://github.com/opencost/opencost) ecosystem. Works with:

| Component | Repo |
|-----------|------|
| Cost external scaler (USD/hour as a KEDA metric) | [keda-cost-scaler](https://github.com/rahmankhanjohn/keda-cost-scaler) |
| Shared-cluster cost splitter (showback per namespace) | [ocost-splitter](https://github.com/rahmankhanjohn/ocost-splitter) |
| GPU cost splitting plugin | [ocost-splitter-gpu](https://github.com/rahmankhanjohn/ocost-splitter-gpu) |

---

## Why

CPU-based autoscaling answers *"is the pod busy?"* — it never asks *"should this workload
exist at this price?"* Cost-aware scaling answers:

- Scale **down** when USD/hour exceeds a ceiling, even if CPU says you could handle more.
- Scale **in** consumer density (fewer parallel consumers = lower queue throughput cost) when
  the budget tightens — see the `ConsumerDepth` recipe below.
- Show finance a per-namespace line, not a cluster-wide blob, using [ocost-splitter](https://github.com/rahmankhanjohn/ocost-splitter).

## Quickstart (3 minutes)

```bash
# 1. Install KEDA + OpenCost (if you haven't)
helm install keda kedacore/keda --namespace keda --create-namespace
kubectl apply -f https://raw.githubusercontent.com/opencost/opencost/develop/kubernetes/opencost.yaml

# 2. Deploy the engine: RBAC, scaler Deployment + Service (all in one file)
kubectl apply -f examples/triggerauth-opencost.yaml
kubectl apply -f examples/keda-cost-scaler-deployment.yaml

# 3. Apply a recipe — this one scales a workload down when its namespace crosses $2.50/hour
kubectl apply -f examples/scaledobject-namespace-cost-ceiling.yaml

# 4. Watch the cost metric flow
kubectl get --raw "/apis/external.metrics.k8s.io/v1beta1?labelSelector=scaler=cost" | jq
```

## Recipes

| File | Pattern | What it does |
|------|---------|--------------|
| [`keda-cost-scaler-deployment.yaml`](examples/keda-cost-scaler-deployment.yaml) | Engine deploy | Scaler Deployment + Service (gRPC :6000) |
| [`scaledobject-namespace-cost-ceiling.yaml`](examples/scaledobject-namespace-cost-ceiling.yaml) | Cost ceiling | Scales in when namespace USD/hour > target |
| [`scaledobject-consumer-depth.yaml`](examples/scaledobject-consumer-depth.yaml) | Consumer density | Fewer parallel RabbitMQ consumers when budget tightens (cost ↔ throughput tradeoff) |
| [`scaledobject-gpu-cost.yaml`](examples/scaledobject-gpu-cost.yaml) | GPU spend | Scales inference replicas against split GPU cost |
| [`triggerauth-opencost.yaml`](examples/triggerauth-opencost.yaml) | Auth | RBAC + TriggerAuthentication wiring for the OpenCost API |

Note: the consumer-density recipe also works **without** the cost scaler —
`ConsumerDepth` is a native RabbitMQ trigger. The cost trigger in that file is
an optional budget guardrail, which is the general shape of this kit: demand
signals do the scaling, cost signals do the vetoing.

Full walkthroughs in [`docs/recipes.md`](docs/recipes.md).

## Dashboard

Import [`dashboards/keda-cost-scaling.json`](dashboards/keda-cost-scaling.json) into Grafana:
namespace USD/hour vs. replica count, cost-ceiling breaches, and estimated savings from
scale-ins. Pairs with the metrics exposed by KEDA's scaler loop.

## FinOps guardrails (read this before "scaling on cost")

1. **Never let cost be the only scale-down signal.** Pair every cost recipe with a
   latency/throughput floor — otherwise you optimize into an outage. All recipes here include one.
2. **Measure at the namespace, not the pod.** Per-pod attribution is noise; use
   [ocost-splitter](https://github.com/rahmankhanjohn/ocost-splitter) for shared-cluster fairness.
3. **Set `minReplicaCount ≥ 1` on customer-facing paths.** Cost ceiling + zero replicas
   equals a revenue incident.
4. **Cooldown > polling interval.** Cost metrics lag spend by minutes; fast reactions chase ghosts.

## Compatibility

- KEDA ≥ 2.12 (external scaler + `ConsumerDepth` mode on RabbitMQ triggers where upstreamed)
- OpenCost ≥ 1.110
- Prometheus for the dashboard panels

## Contributing

Recipes are meant to be copied into *your* repo, not vendored. If a recipe taught you
something, open a PR with what changed — especially the numbers that surprised you.

## License

[MIT](LICENSE) — zero runtime dependencies in the kit itself.
