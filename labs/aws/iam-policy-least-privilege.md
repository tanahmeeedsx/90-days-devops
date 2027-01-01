# AWS IAM Least Privilege Lab

## Objective
Build a narrowly scoped policy for a test workload.

## Exercise
Start with the exact API actions and resource ARNs required. Use IAM policy simulation and CloudTrail evidence to identify missing or excessive permissions.

## Validate
Confirm required actions succeed and unrelated actions are denied. Review trust policy separately from permissions policy.

## Safety
Use a sandbox account and temporary role. Never paste access keys into source files or commit policy documents containing sensitive identifiers.