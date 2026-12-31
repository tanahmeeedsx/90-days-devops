# Prometheus Alert Rule Testing Lab

## Objective
Validate alert expressions and routing before relying on them during an incident.

## Steps
1. Write an alert with a clear symptom, threshold, and `for` duration.
2. Validate syntax with `promtool check rules <file>`.
3. Test expressions in Prometheus against representative time ranges.
4. Use `promtool test rules <test-file>` for expected firing and non-firing cases.
5. Confirm labels, annotations, runbook URL, and Alertmanager routing.

## Quality checklist
Avoid high-cardinality labels, missing ownership, noisy thresholds, and alerts without an actionable response. Record false-positive and missed-detection findings.