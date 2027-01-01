# Trivy Filesystem Scanning Lab

## Objective
Scan a project for known vulnerabilities, misconfigurations, and exposed secrets.

## Exercise
Run Trivy filesystem scanning against a disposable working tree. Review findings, severity, affected dependency, fix version, and reachability context where available.

## Remediation
Update dependencies or configuration and rescan. Add appropriate ignore exceptions only with justification, owner, and expiry.

## Safety
Do not commit real secrets or upload private source to unapproved scanning services.