# CI Artifact Versioning and Provenance Lab

## Objective
Make build outputs traceable and deploy the exact artifact that passed tests.

## Practice
Tag artifacts with a commit SHA and build metadata. Record immutable image digests, dependency versions, and build workflow identity.

## Validate
Promote the same digest between test and deployment environments rather than rebuilding from a mutable tag. Verify provenance and access controls.

## Record
Capture artifact ID, source revision, workflow run, scan result, and deployment target.