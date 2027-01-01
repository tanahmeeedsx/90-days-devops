# Terraform Module Design Lab

## Objective
Create a reusable module with a clear input and output contract.

## Practice
Define typed variables, descriptions, validation rules, sensible defaults, and outputs. Keep provider configuration and environment-specific values at the root module where practical.

## Quality checks
Run `terraform fmt -check`, `terraform validate`, and a plan in a disposable environment. Document module versioning and backward compatibility.

## Safety
Do not place secrets in variables that may be stored in state. Never commit state files.