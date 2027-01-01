# journalctl Log Investigation Lab

## Objective
Find service and boot failures using the systemd journal.

## Practice
- Inspect the current boot with `journalctl -b`.
- Filter by unit using `journalctl -u <unit>`.
- Review priority levels with `-p warning`.
- Bound output with `--since`, `--until`, and `-n`.
- Follow new entries with `-f`.

## Record
Capture the time window, unit, first causal error, and related dependency messages. Redact secrets before sharing logs.