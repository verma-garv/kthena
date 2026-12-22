# Least Request Plugin Design

## Summary

The router uses two signals to distribute inference work. The `least-request` Filter plugin excludes candidates whose engine reports a waiting queue at or above the configured threshold. The Score plugin ranks the remaining candidates using router-tracked in-flight requests and the engine's most recently scraped running count.

## 1. Filter and score

The engine's waiting gauge reports work already queued inside that engine. It can reflect requests from sources other than the current router. Filter compares that gauge to `maxWaitingRequests`, which defaults to 10. When enabled, Filter removes the candidate at the threshold as well as above it.

Scoring estimates load separately:

```text
estimatedQueued = max(onFlight - running, 0)
load = inflightRequestWeight × onFlight + waitingRequestWeight × estimatedQueued
```

`onFlight` counts upstream requests the router is still handling, including peer counts when Redis sharing is active. `running` comes from the last engine metrics scrape. Subtraction estimates the portion already dispatched that the engine has yet to report running. Clamping at zero accounts for cases where the engine reports more running requests than the router is tracking. This estimate can diverge from the engine's waiting gauge because the two inputs cover different sources and update at different times.

The implementation converts load to a 0–100 score using the highest candidate load as the denominator. If that load is zero, all candidates score 100. The scheduler can combine this score with other weighted plugins. See the [plugin implementation](../../pkg/kthena-router/scheduler/plugins/least_request.go).

## 2. Request accounting

### Aggregated backends

For each upstream attempt, the router captures the selected pod's identity and increments its count immediately before proxying. When the proxy call returns after a response or error, the router decrements the same identity. A streaming attempt stays in flight until the proxy finishes handling it. If the router retries against another backend, the previous attempt is released before the next is counted.

### Prefill and decode backends

The router gives the connector increment and decrement hooks for the selected prefill and decode pods. The connector counts each upstream phase around its actual request. A sequential connector, such as the HTTP connector, releases prefill before starting decode. If prefill fails, decode never starts and acquires no count. SGLang runs the phases concurrently. It releases each count when that phase returns and cancels the peer when a phase fails.

The count tracks upstream work from dispatch until the proxy or connector returns, including error and cancellation paths. It is separate from how long the engine may continue processing a canceled request. See the [router proxy](../../pkg/kthena-router/router/router.go) and [connectors](../../pkg/kthena-router/connectors).

## 3. Cross-router accounting and freshness

Each router updates its local counts in memory. With Redis enabled, it publishes a snapshot under its own router key and refreshes counts published by other replicas on a 100 ms interval. The value used for scoring is the local count plus the last successful snapshot of peer counts. Request scheduling uses those in-memory values.

Each router hash expires after three seconds without a publish. A normal shutdown withdraws the router's snapshot. If a router crashes, its last snapshot expires, so peers can stop counting that router's work on a subsequent refresh. If Redis reads fail, the router keeps the most recent peer snapshot for up to three seconds from the last successful read, then falls back to its own counts. A successful read restores peer accounting. If Redis is unavailable at startup, the router starts with local accounting.

The peer snapshot can lag behind local dispatches. The engine's running and waiting gauges have a separate freshness bound determined by the metrics scrape interval, which defaults to one second, and by scrape success. Increasing the score's waiting weight makes discrepancies between the two signals more influential. See the [Redis accounting change](https://github.com/volcano-sh/kthena/pull/2381) and [counter implementation](../../pkg/kthena-router/datastore/on_flight_counter.go).

## 4. Pod removal and replacement

The count key includes namespace, pod name, and pod UID. An attempt keeps the identity captured at dispatch so its completion can decrement the original count after that pod leaves the datastore. If the same pod becomes eligible again, outstanding requests still contribute to its count. A replacement pod with the same namespace and name has a different UID and starts with its own count. Peer snapshots use the same identity so old work does not affect the replacement's score.
