# Kubernetes Rolling Update and Rollback Lab

## Objective
Practice controlled application rollout and recovery.

## Exercise
1. Deploy a test Deployment with multiple replicas and readiness probes.
2. Update the image to a known test version.
3. Watch `kubectl rollout status deployment/<name>`.
4. Inspect ReplicaSets and pod events.
5. Trigger rollback with `kubectl rollout undo deployment/<name>` in the lab.
6. Verify all replicas become Ready and the expected image is running.

## Record
Capture rollout duration, failure signal, rollback duration, and any disruption. Understand that database migrations may not be reversible by rolling back an image.