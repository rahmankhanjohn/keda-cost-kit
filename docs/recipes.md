# Recipes — patterns and the numbers behind them

Each recipe is a copy-paste starting point. The numbers (USD ceilings, latency
floors, stabilization windows) are field-sensible defaults, not gospel — tune
them against your own OpenCost data.

---

## 1. Cost ceiling (scale-in under budget pressure)

**Files:** [`scaledobject-namespace-cost-ceiling.yaml`](../examples/scaledobject-namespace-cost-ceiling.yaml)

The core pattern. KEDA's external scaler exposes `namespace_cost_usd_per_hour`
(from OpenCost, split by [ocost-splitter](https://github.com/rahmankhanjohn/ocost-splitter)
in shared clusters). Set the target to your ceiling:

- Above target → HPA wants fewer replicas → scale in.
- Below target → HPA is satisfied → normal demand-based triggers dominate.

### Choosing the ceiling

```
ceiling = monthly_budget / (730 hours) × namespace_share
```

If `payments` owns 20% of a $15k/month budget: `15000 / 730 × 0.2 ≈ $4.10/hour`.
Start **20% below** that number — cost metrics lag real spend by 5–15 minutes
(OpenCost's sampling window), and you want headroom before breach, not after.

### The latency guardrail is not optional

Every cost recipe here pairs the cost trigger with a p95 latency trigger.
KEDA aggregates multiple triggers by taking the **max** proposed replica count,
so if latency breaches, the latency trigger's high value pins the scale and
cost cannot shed replicas. Remove the guardrail only for batch/queue workers
with no SLO.

---

## 2. Consumer density (cost ↔ throughput tradeoff)

**Files:** [`scaledobject-consumer-depth.yaml`](../examples/scaledobject-consumer-depth.yaml)

Classic queue scaling keeps message latency flat by adding consumers until the
queue drains. That's the expensive direction: every consumer is a pod, and pods
are money.

The density pattern inverts it: **fix the consumer count near the cost-optimal
point** and let queue depth breathe instead. Use `ConsumerDepth` (consumer count
as the metric) to hold ~N consumers, and only add more while the namespace is
under its cost ceiling.

When to use:

- Queue consumers where minutes of lag are acceptable (ETL, fan-out, batch APIs)
- Not for: user-facing request queues with tight p99 targets

### Sizing N

Measure messages-per-second per consumer (`deliverGetRate / consumers`), then:

```
N = peak_acceptable_backlog_minutes × 60 × consume_rate_per_consumer
```

The ScaledJob variant in the same file shows the batch shape: jobs spin up only
while both messages AND budget allow.

---

## 3. GPU spend gate (AI/ML workloads)

**Files:** [`scaledobject-gpu-cost.yaml`](../examples/scaledobject-gpu-cost.yaml)

GPU nodes dominate AI spend, and naive node autoscaling reacts *after* the
queue explodes. The gate pattern scales inference replicas against the
**split** GPU cost share (from [ocost-splitter-gpu](https://github.com/rahmankhanjohn/ocost-splitter-gpu)),
not raw node price:

- Real demand signal: `vllm:num_requests_waiting` (swap in your stack's queue metric)
- Budget signal: namespace's GPU USD/hour share
- `minReplicaCount: 1` keeps one warm replica — cold-starting a GPU pod is 2–5
  minutes of image pull + model load, which is its own outage.

### Long cooldowns are deliberate

`cooldownPeriod: 900` and a 15-minute scale-down stabilization window exist
because GPU scale decisions are expensive in *both* directions: shedding a
replica that's needed means a re-warm penalty later. Cost-driven scaling should
be slower than demand-driven scaling, always.

---

## 4. Wiring the scaler (TriggerAuthentication)

**Files:** [`triggerauth-opencost.yaml`](../examples/triggerauth-opencost.yaml)

The scaler service account needs only `services/proxy` get on OpenCost's
`opencost:9003`. Nothing else — resist widening the role; cost readers don't
need write anywhere.

---

## Anti-patterns we've seen break production

| Anti-pattern | What happens |
|---|---|
| Cost as the *only* scale-down signal | Friday-night batch finishes, cost signal drops, replicas shed, Monday traffic eats p95 |
| Per-pod cost targets | OpenCost sampling noise per pod is larger than the target; HPA oscillates |
| `minReplicaCount: 0` on revenue paths | "Free" idle time is real, but so is the 40-second cold start when the customer returns |
| Ceiling without share-splitting | One noisy namespace eats the cluster's ceiling; everyone else gets scale-in pressure they didn't earn |
| Cost polling < 30s | You're rate-limiting your own OpenCost API and chasing ghosts |

## Where the metrics come from

```
OpenCost (node+PV costs)
  └─> ocost-splitter        # fair share across namespaces (shared cluster)
        └─> keda-cost-scaler   # USD/hour as a KEDA external metric
              └─> ScaledObject     # these recipes
```
