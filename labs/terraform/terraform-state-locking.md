# Terraform State Locking Lab

## Objective
Understand why shared Terraform state must be protected from concurrent writes.

## Exercise
1. Configure a supported remote backend with locking enabled.
2. Initialize the working directory and inspect backend configuration.
3. Start a plan/apply from one session in a disposable environment.
4. Attempt a concurrent operation from a second session and observe the lock behavior.
5. Release locks only after confirming no operation is active.

## Safety
Never delete a lock record to bypass a running operation. Back up state before recovery and follow backend-specific recovery guidance.

## Evidence
Record backend type, lock behavior, state backup location, and recovery steps. Do not commit state files or credentials.