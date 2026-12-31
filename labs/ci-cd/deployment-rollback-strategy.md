# Deployment Rollback Strategy Lab

## Objective
Practice a safe rollback for a failed application release.

## Preparation
Define release identifiers, health checks, database compatibility constraints, and rollback ownership. Keep the previous known-good artifact available.

## Exercise
1. Deploy a test release to a disposable environment.
2. Introduce a controlled failure or failing health check.
3. Stop further rollout and assess impact.
4. Roll back to the previous immutable artifact.
5. Verify service health and data compatibility.

## Record
Capture detection time, rollback duration, verification signals, and any irreversible migration risk. Prefer expand-and-contract database migrations so application rollback remains possible.