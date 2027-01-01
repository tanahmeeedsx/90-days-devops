# Kubernetes Persistent Volume Lifecycle Lab

## Objective
Understand PVC binding, storage classes, access modes, and reclaim behavior.

## Exercise
Create a test PVC, mount it in a pod, write a marker file, and recreate the pod. Observe whether data persists. Inspect PV reclaim policy and PVC events.

## Validate
Delete the test claim only after confirming the data is disposable. Record whether the backing volume is retained, recycled where supported, or deleted.

## Safety
Never test deletion or reclaim behavior against valuable data. Confirm storage snapshots and recovery requirements separately.