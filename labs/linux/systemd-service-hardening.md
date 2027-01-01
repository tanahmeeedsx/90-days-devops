# systemd Service Hardening Lab

## Objective
Apply safe systemd sandboxing to a disposable service.

## Exercise
Create a test unit and review supported directives such as `NoNewPrivileges`, `PrivateTmp`, `ProtectSystem`, `ProtectHome`, `ReadWritePaths`, and `RestrictSUIDSGID`.

## Validate
Run `systemd-analyze security <unit>`, inspect service logs, and test required read/write paths. Apply one restriction at a time and confirm the service still works.

## Safety
Do not harden a production unit without dependency testing, owner approval, and a rollback plan.