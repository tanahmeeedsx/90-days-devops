# Terraform Plan Review Checklist

## Before apply
- Confirm workspace, account, region, and backend state.
- Review resource creates, updates, replacements, and deletes.
- Investigate unexpected drift and sensitive-value changes.
- Check IAM, network exposure, encryption, and backup implications.
- Confirm cost and quota impact for material changes.

## Approval
Require an independent review for production changes. Save the plan artifact securely and ensure it matches the reviewed configuration.

## After apply
Verify actual resources, outputs, monitoring, and state consistency. Record any deviation from the plan.