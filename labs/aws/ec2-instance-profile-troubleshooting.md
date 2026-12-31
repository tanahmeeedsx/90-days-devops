# EC2 Instance Profile Troubleshooting Lab

## Objective
Diagnose workload access to AWS APIs through an EC2 instance profile.

## Checks
- Confirm the intended IAM role is attached to the instance.
- Verify the role trust policy allows EC2 to assume it.
- Inspect attached policies and resource scoping.
- Check instance metadata options and whether IMDS access is intentionally restricted.
- Review CloudTrail for denied API actions.

## Safety
Do not print or copy temporary credentials. Avoid embedding static access keys in user data or application files.

## Validation
Test one required API call from the workload and confirm unrelated actions remain denied.