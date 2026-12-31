# Docker Image Size Optimization Lab

## Objective
Reduce image size and attack surface without hiding required runtime dependencies.

## Practice
- Inspect image layers with `docker history <image>`.
- Use a suitable small base image and a multi-stage build.
- Copy only runtime artifacts into the final stage.
- Combine package installation and cache cleanup in the same build layer.
- Add a `.dockerignore` for source-control metadata, local environments, and build outputs.

## Validate
Build from a clean context, run tests in the final image, inspect image size, and scan for known vulnerabilities. Record before/after sizes and any trade-offs.