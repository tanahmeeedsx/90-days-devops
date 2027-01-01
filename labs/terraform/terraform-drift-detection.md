# Terraform Drift Detection Lab

## Objective
Understand how out-of-band infrastructure changes appear in Terraform plans.

## Exercise
Apply a small test resource, modify one supported attribute outside Terraform, then run a refresh-aware plan. Inspect the proposed reconciliation.

## Record
Classify the drift, identify its owner and cause, and decide whether code or infrastructure should be authoritative.

## Safety
Do not apply a drift correction until the change is reviewed. Protect state and use a disposable account.