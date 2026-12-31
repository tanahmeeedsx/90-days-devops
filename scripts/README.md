# Scripts

Store reusable Bash and Python automation here.

## Standards

- Use clear names and include a short usage example.
- Validate inputs and fail safely.
- Use meaningful exit codes and actionable error messages.
- Quote shell variables and handle paths with spaces.
- Avoid hard-coded credentials, tokens, and environment-specific secrets.
- Make destructive actions opt-in and explain their impact.
- Include dry-run mode where practical.
- Add tests or a verification procedure.
- Document dependencies and supported platforms.

Suggested layout:

```text
scripts/
├── bash/
├── python/
└── README.md
```
