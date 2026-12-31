# Amazon S3 Public Access Audit Lab

## Objective
Review bucket exposure and apply least-privilege access controls.

## Checks
Inspect account- and bucket-level Block Public Access settings, bucket policies, ACL configuration where enabled, and access-point policies. Use IAM Access Analyzer for external access findings.

## Practice
Use a non-production bucket. Confirm private access works for the intended role, anonymous access is denied, and required application access remains functional.

## Record
Document bucket owner, intended principals, policy changes, validation results, and review date. Do not upload sensitive data to a test bucket.