# AWS Security Group Review Lab

## Objective
Review network exposure and reduce unnecessary inbound access.

## Checklist
- Identify the resource and owner attached to each group.
- Map each rule to a documented application flow.
- Remove stale or duplicate rules after validation.
- Prefer specific source security groups or CIDRs over broad ranges.
- Review outbound rules against actual dependencies.

## Validate
Test required connectivity from approved sources and confirm unrelated paths are blocked. Record the before/after rule set and change approval.