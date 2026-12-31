# GitHub Actions Permissions Review Lab

## Objective
Reduce the blast radius of CI workflows.

## Review
- Set workflow-level permissions to the minimum required.
- Grant job-level permissions only where needed.
- Pin third-party actions to reviewed immutable references.
- Avoid exposing secrets to untrusted pull-request code.
- Use OIDC and short-lived cloud credentials for deployments.
- Separate build and deployment privileges.

## Validation
Test that read-only jobs cannot write packages or deploy, and that deployment jobs can access only intended environments. Record exceptions and owners.