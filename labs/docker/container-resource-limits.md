# Docker Container Resource Limits Lab

## Objective
Observe how CPU and memory limits affect a disposable container.

## Inspect
```bash
docker stats --no-stream
docker inspect <container> --format '{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}}'
```

## Practice
1. Run a non-critical test workload.
2. Apply a conservative memory limit with `--memory` and a CPU quota with `--cpus`.
3. Observe usage and application behavior under controlled load.
4. Inspect container state and exit information if it is OOM-killed.
5. Remove the test container after recording results.

## Learnings to record
Document configured limits, observed peak usage, throttling or OOM symptoms, and a reasoned limit adjustment. Do not apply experimental limits to production workloads without capacity data and a rollback plan.