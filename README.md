# 90 Days of DevOps

A focused, hands-on 90-day challenge to strengthen practical DevOps skills through daily learning, labs, troubleshooting, automation, and production-style projects.

This repository is my engineering journal and evidence of work—not a collection of copied notes. Every topic should lead to something I can run, test, break safely, fix, explain, and document.

**Challenge:** 1 January – 31 March 2027  
**Duration:** 90 calendar days  
**Focus:** Linux • Networking • Git • Bash/Python • Docker • CI/CD • AWS • Terraform • Kubernetes • Observability • DevSecOps

---

## Objectives

By the end of the challenge, I aim to:

- Build strong Linux and networking troubleshooting fundamentals.
- Automate repeatable operational tasks with Bash and Python.
- Containerize applications and understand Docker networking and storage.
- Design and implement CI/CD pipelines with quality and security checks.
- Build AWS infrastructure using both the console/CLI and Terraform.
- Deploy and operate workloads on Kubernetes.
- Monitor systems, investigate incidents, and improve reliability.
- Apply security fundamentals across infrastructure and delivery pipelines.
- Complete end-to-end projects and explain the trade-offs behind the implementation.

## How I will work

The daily loop:

1. **Learn** — understand one focused concept from reliable documentation.
2. **Build** — perform a hands-on lab or implement a small feature.
3. **Break safely** — reproduce a failure in a disposable/local environment when appropriate.
4. **Troubleshoot** — gather evidence, identify the root cause, and recover.
5. **Verify** — prove the expected state with commands, tests, logs, or metrics.
6. **Document** — record what I did, what failed, what I learned, and useful references.
7. **Commit** — make a small, meaningful Git commit.

I will prioritize understanding and reproducible evidence over commit counts or streaks. No credentials, private keys, tokens, personal data, or real production secrets will be committed.

## 90-day roadmap

The roadmap is a guide, not a rigid checklist. I can adjust depth based on what the labs reveal.

| Phase | Days | Focus | Expected evidence |
|---|---:|---|---|
| 1 | 01–07 | Linux, shell, processes, systemd, storage | Linux administration labs |
| 2 | 08–14 | Networking, DNS, HTTP(S), SSH, firewalls | Network diagnostic labs |
| 3 | 15–21 | Git, GitHub, Bash and Python automation | Reusable scripts and workflows |
| 4 | 22–28 | Docker, images, volumes, networks, Compose | Containerized application |
| 5 | 29–35 | CI/CD, GitHub Actions, testing, artifacts | Automated build/test pipeline |
| 6 | 36–42 | AWS fundamentals, IAM, VPC, EC2, S3 | Secure AWS infrastructure lab |
| 7 | 43–49 | Terraform, state, modules, remote workflows | Infrastructure as Code project |
| 8 | 50–56 | Kubernetes fundamentals, workloads, services | Local Kubernetes deployment |
| 9 | 57–63 | Kubernetes configuration, storage, ingress, Helm | Deployable Kubernetes application |
| 10 | 64–70 | Monitoring, Prometheus, Grafana, logs, alerting | Observable service and dashboard |
| 11 | 71–77 | DevSecOps, image/IaC scanning, secrets, hardening | Security checks in CI/CD |
| 12 | 78–84 | Reliability, incident response, backups, recovery | Operational runbooks and drills |
| 13 | 85–90 | Capstone, review, documentation, retrospective | End-to-end portfolio project |

## Repository structure

```text
90-days-devops/
├── README.md
├── ROADMAP.md
├── PROGRESS.md
├── daily-logs/
│   └── TEMPLATE.md
├── labs/
│   └── README.md
├── projects/
│   └── README.md
├── scripts/
│   └── README.md
├── notes/
│   └── README.md
└── resources/
    └── README.md
```

- **daily-logs/** — short, dated records of daily work.
- **labs/** — step-by-step practical exercises with commands and verification.
- **projects/** — larger, end-to-end implementations.
- **scripts/** — reusable Bash/Python automation with safe defaults.
- **notes/** — concise explanations, diagrams, and troubleshooting knowledge.
- **resources/** — official documentation and high-quality learning references.

## Daily log format

Use [daily-logs/TEMPLATE.md](daily-logs/TEMPLATE.md) for each study day. Keep logs concise and evidence-based. Link to the relevant lab, script, project, issue, or commit.

## Progress

Track the challenge in [PROGRESS.md](PROGRESS.md). Update the status only after completing and verifying the work.

- [ ] Day 01
- [ ] Day 02
- [ ] Day 03
- [ ] Day 04
- [ ] Day 05
- [ ] Day 06
- [ ] Day 07

The full 90-day tracker is maintained in [PROGRESS.md](PROGRESS.md).

## Existing hands-on work

- [Linux Production Troubleshooting](https://github.com/tanahmeeedsx/linux-production-troubleshoot) — Linux operations, diagnostics, recovery procedures, and production-style runbooks.

This challenge builds on that foundation and expands into the wider DevOps toolchain.

## Learning principles

- Prefer official documentation and hands-on experiments.
- Explain concepts in my own words; do not copy tutorials as notes.
- Keep labs reproducible: prerequisites, steps, expected output, and cleanup.
- Use disposable environments for failure injection and destructive experiments.
- Record mistakes and root causes—they are part of the learning.
- Keep cloud costs under control; destroy temporary resources after verification.
- Never expose secrets or scan/test systems without explicit authorization.

## Definition of done

A day is complete when I have:
- Studied a clearly defined topic.
- Completed a practical task or a meaningful project increment.
- Verified the result.
- Written a short log with evidence and lessons learned.

A missed day is not a failed challenge. Resume from the next day and keep the work honest.

---

**Goal:** become a stronger, more confident DevOps engineer by building, operating, troubleshooting, and explaining real systems.
