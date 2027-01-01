# Kubernetes NetworkPolicy Basics Lab

## Objective
Test namespace-level pod traffic restrictions in a cluster with a supporting network plugin.

## Exercise
Create two test namespaces and workloads. Apply a default-deny ingress policy, then allow only a specific pod selector and port.

## Validate
Test permitted and denied connections from disposable pods. Confirm DNS and required egress are intentionally handled.

## Note
NetworkPolicy resources have no effect unless the cluster networking implementation enforces them. Document the CNI and test results.