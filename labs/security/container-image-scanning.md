# Container Image Scanning Lab

## Objective
Add vulnerability scanning to the image build and release workflow.

## Exercise
1. Build a test image from a pinned base image.
2. Scan it with an approved scanner such as Trivy.
3. Review findings by severity, fix availability, and runtime relevance.
4. Update vulnerable packages or base image and rebuild.
5. Add a CI gate for agreed severity thresholds with documented exceptions.

## Record
Save scanner version, image digest, findings summary, remediation, and rescan result. Avoid treating every finding as equally exploitable; document risk decisions.