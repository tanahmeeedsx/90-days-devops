# Operational Lab Template

Use this template for each hands-on day of the 90 Days of DevOps challenge. A lab is complete when the result is reproducible and the evidence supports the conclusion—not merely when commands have been run.

## Lab metadata
- **Day / date:**
- **Topic:**
- **Environment:** local / disposable VM / cloud sandbox
- **Objective:**
- **Prerequisites:**
- **Estimated cost and cleanup plan (if cloud):**

## 1. Hypothesis and expected state
Describe what should happen and how success will be measured. List assumptions that could invalidate the test.

## 2. Safety checks
- Confirm the account, region, cluster, host, and namespace.
- Identify commands that mutate state.
- Back up or snapshot important data when appropriate.
- Never commit credentials, tokens, private keys, kubeconfigs, or personal data.
- Define a stop condition and a cleanup procedure.

## 3. Procedure
Record commands in execution order. Explain important flags and expected output. Separate observation commands from commands that change state.

## 4. Evidence
Capture relevant output, logs, metrics, screenshots, or test results. Redact secrets and identifiers. Include timestamps and versions where they affect reproducibility.

## 5. Failure injection (optional)
Use only a disposable environment. State exactly what failure is being simulated, the expected impact, and the rollback method. Never inject faults into shared or production infrastructure without explicit authorization.

## 6. Troubleshooting and root cause
| Observation | Evidence | Interpretation | Next check |
|---|---|---|---|
| | | | |

## 7. Verification
Repeat the original success criteria after the change. Include tests that demonstrate the system recovered, not only that a process is running.

## 8. Cleanup
List resources created, commands used to remove them, and how you verified cleanup. For paid cloud resources, confirm there are no leftover instances, disks, snapshots, addresses, load balancers, or log retention costs.

## 9. Reflection
- What did I learn?
- What assumption was wrong?
- What would I monitor or automate next?
- What documentation did I consult?

## Definition of done
A focused objective, safe procedure, evidence, verified outcome, cleanup, and a concise explanation are all present.
