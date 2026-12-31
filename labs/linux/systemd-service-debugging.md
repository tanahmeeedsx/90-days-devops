# Systemd Service Debugging Lab

## Objective
Practice diagnosing a failed Linux service using read-only checks before changing configuration.

## Commands
```bash
systemctl status <service> --no-pager
journalctl -u <service> -b --no-pager -n 100
systemctl cat <service>
systemctl list-dependencies <service>
```

## Exercise
1. Select a non-critical test service.
2. Capture its active state, exit code, and recent journal entries.
3. Identify whether the failure is caused by configuration, permissions, dependencies, or a missing executable.
4. Apply one controlled correction in a disposable VM.
5. Restart and verify the service.

## Evidence
Save the initial status, relevant log excerpt, root cause, change, and post-change status. Never experiment on a production service without authorization.