# AWS IAM Least-Privilege Review Lab

## Objective
Review permissions and reduce unnecessary access without interrupting workloads.

## Workflow
1. Identify the principal, attached policies, trust relationships, and intended tasks.
2. Review CloudTrail activity and Access Analyzer findings where available.
3. Map required actions to specific resources and conditions.
4. Test a narrower policy in a non-production environment.
5. Remove obsolete permissions only after owner approval and validation.

## Guardrails
Do not paste credentials into notes. Avoid wildcard actions/resources unless explicitly justified. Keep a rollback policy and document the principal owner, review date, and evidence.