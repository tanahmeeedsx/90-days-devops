# Kubernetes Probe Configuration Lab

## Objective
Understand startup, readiness, and liveness probe responsibilities.

## Exercise
Deploy a test workload with a slow startup and a temporary unhealthy state. Configure startupProbe to allow initialization, readinessProbe to control traffic eligibility, and livenessProbe to restart a stuck process.

## Validate
Observe pod conditions and events. Confirm a readiness failure removes the pod from service endpoints without necessarily restarting it.

## Caution
Aggressive liveness settings can create restart loops. Tune thresholds from measured startup and recovery behavior.