# Kubernetes Requests and Limits Lab

## Objective
Learn how resource requests influence scheduling and limits constrain runtime usage.

## Exercise
Deploy a test workload with explicit CPU and memory requests/limits. Observe scheduling and runtime behavior using `kubectl describe pod` and `kubectl top pod` where metrics are available.

## Investigate
Compare requested capacity with observed usage. Identify CPU throttling, memory pressure, OOMKilled events, and Pending pods caused by insufficient allocatable resources.

## Record
Capture workload profile, configured values, observed peak, and tuning rationale. Avoid copying production limits without workload measurements.