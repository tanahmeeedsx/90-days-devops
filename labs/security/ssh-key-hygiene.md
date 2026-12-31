# SSH Key Hygiene Lab

## Objective
Practice secure SSH key lifecycle management.

## Exercise
Generate a dedicated key for a test environment, protect it with a passphrase, and add it to an authorized test account. Verify access, then remove the key and confirm access is denied.

## Review
Inventory old keys, identify owners and purpose, check file permissions, and define rotation/revocation steps. Prefer short-lived certificates or managed access where available.

## Safety
Never commit private keys or paste them into chat, issue trackers, or CI logs. Use a disposable VM and avoid changing production access during practice.