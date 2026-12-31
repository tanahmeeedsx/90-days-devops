# 90-Day DevOps Roadmap

**Challenge window:** 1 January – 31 March 2027  
**Total:** 90 days

This plan moves from core operating-system and networking skills to automation, containers, delivery pipelines, cloud infrastructure, orchestration, observability, security, and a capstone.

## Phase 1 — Linux foundations (Days 01–07)
- Linux filesystem hierarchy, navigation, file operations
- Users, groups, permissions, ownership, ACLs
- Processes, signals, jobs, resource inspection
- systemd, services, timers, boot basics
- Storage, filesystems, mounts, disk and inode usage
- Logs, journalctl, logrotate
- Shell fundamentals and a Linux administration lab

**Deliverable:** documented Linux admin lab with verification commands.

## Phase 2 — Networking fundamentals (Days 08–14)
- TCP/IP, OSI, ports, sockets, routing
- IPv4, CIDR, subnetting, private/public addressing
- DNS resolution and troubleshooting
- DHCP, NAT, gateways, firewalls
- HTTP, HTTPS, TLS, certificates
- SSH, secure remote access
- Packet inspection and a network troubleshooting lab

**Deliverable:** network diagnostic notes and repeatable tests.

## Phase 3 — Git and automation (Days 15–21)
- Git internals, commits, branches, merges, rebase
- GitHub collaboration, pull requests, review workflow
- Bash variables, conditions, loops, functions, exit codes
- Safe scripting, input validation, logging
- Python for files, APIs, subprocesses, and automation
- Scheduling and operational automation
- Build and test a small automation toolkit

**Deliverable:** version-controlled scripts with usage instructions and tests.

## Phase 4 — Docker and containers (Days 22–28)
- Containers vs virtual machines
- Images, layers, registries, tags
- Dockerfile best practices and multi-stage builds
- Volumes, bind mounts, persistence
- Bridge networks, DNS, port publishing
- Docker Compose, health checks, environment configuration
- Containerize and operate a small application

**Deliverable:** reproducible Compose-based application stack.

## Phase 5 — CI/CD (Days 29–35)
- CI/CD concepts and pipeline design
- GitHub Actions workflows, triggers, jobs, runners
- Build, lint, test, package, and publish
- Artifacts, caching, environments
- Secrets and OIDC-based authentication concepts
- Deployment strategies and rollback
- Build a complete CI pipeline

**Deliverable:** pipeline that validates every change and produces a deployable artifact.

## Phase 6 — AWS foundations (Days 36–42)
- AWS account safety, regions, availability zones, billing alerts
- IAM users, roles, policies, least privilege
- VPC, subnets, route tables, internet/NAT gateways
- Security groups and network ACLs
- EC2, EBS, S3
- Load balancing and autoscaling concepts
- Deploy a small service in a controlled environment

**Deliverable:** architecture diagram and a working, cost-conscious AWS lab.

## Phase 7 — Terraform and IaC (Days 43–49)
- Declarative IaC and Terraform workflow
- Providers, resources, data sources, variables, outputs
- State, locking, drift, import
- Modules and reusable configuration
- Validation, formatting, plan review
- Remote state and secure collaboration concepts
- Provision and destroy a small AWS environment

**Deliverable:** documented Terraform project with safe plan/apply/destroy workflow.

## Phase 8 — Kubernetes foundations (Days 50–56)
- Cluster architecture and control plane
- Pods, Deployments, ReplicaSets
- Services and service discovery
- Namespaces, labels, selectors
- ConfigMaps and Secrets
- Requests, limits, probes
- Deploy and troubleshoot workloads locally

**Deliverable:** Kubernetes manifests and a working local deployment.

## Phase 9 — Kubernetes operations (Days 57–63)
- PersistentVolumes and PersistentVolumeClaims
- Ingress and ingress controllers
- RBAC and service accounts
- Helm charts and values
- Rolling updates and rollbacks
- Resource troubleshooting and events
- Package and deploy an application

**Deliverable:** repeatable application deployment with operational notes.

## Phase 10 — Observability (Days 64–70)
- Metrics, logs, traces, and the four golden signals
- Prometheus scraping and PromQL basics
- Grafana dashboards
- Alert rules and alert quality
- Application and infrastructure instrumentation
- Log collection and correlation
- Create a useful service dashboard

**Deliverable:** observable service with dashboard and actionable alerts.

## Phase 11 — DevSecOps (Days 71–77)
- Linux and cloud security hardening
- Secrets management and rotation principles
- Dependency and container image scanning
- IaC security scanning
- SAST and software supply-chain basics
- CI pipeline security gates
- Threat modeling a small deployment

**Deliverable:** security checks integrated into a delivery pipeline.

## Phase 12 — Reliability and operations (Days 78–84)
- SLI, SLO, SLA, error budgets
- Incident response and communication
- Runbooks and operational readiness
- Backup strategy and restore testing
- Capacity, performance, and failure analysis
- Resilience and recovery drills
- Post-incident review and corrective actions

**Deliverable:** runbooks and evidence from a safe recovery exercise.

## Phase 13 — Capstone and review (Days 85–90)
- Choose a realistic application and architecture
- Containerize and automate its build/test process
- Provision infrastructure using Terraform
- Deploy to Kubernetes or a suitable cloud runtime
- Add monitoring, logs, security checks, and documentation
- Test failure recovery, clean up resources, and publish the final review

**Deliverable:** end-to-end DevOps portfolio project with architecture, setup guide, pipeline, operational documentation, and lessons learned.

---

## Adaptation rules

- If a topic is already familiar, spend less time on theory and more on practical depth.
- If a lab exposes a gap, adjust the schedule instead of rushing forward.
- Prefer one complete, well-documented implementation over several shallow demos.
- Record the actual date worked in daily logs; roadmap day numbers represent challenge sequence, not a claim that every day was completed.
