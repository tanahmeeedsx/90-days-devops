# EC2 cloud-init Troubleshooting Lab

## Objective
Investigate first-boot configuration failures on a disposable EC2 instance.

## Checks
Review `/var/log/cloud-init.log`, `/var/log/cloud-init-output.log`, and `cloud-init status --long`. Validate user-data syntax, package repository access, IAM permissions, and service startup ordering.

## Recovery
Fix the source user-data or image configuration and launch a fresh test instance where possible. Avoid repeatedly rerunning non-idempotent user-data commands on a live host.

## Record
Capture the failed stage, root cause, corrected configuration, and successful first-boot result.