# CI Secret Management Lab

## Objective
Prevent credentials from leaking through pipelines, logs, artifacts, and pull requests.

## Practice
- Store credentials in the CI platform's protected secret store.
- Scope secrets to the smallest repository/environment and workflow.
- Prefer short-lived OIDC credentials over long-lived cloud keys.
- Mask values, but do not rely on masking as the only control.
- Never expose deployment secrets to untrusted fork pull requests.
- Rotate credentials after suspected exposure.

## Validation
Create a test workflow that confirms secret absence from logs and artifacts. Review workflow permissions and record the approved secret owner and rotation process.