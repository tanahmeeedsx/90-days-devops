# Docker Volume Backup and Restore Lab

## Objective
Practice a controlled backup and restore of a named volume.

## Exercise
Use a disposable volume and test data. Stop or quiesce the writer for application-consistent backup, archive the volume contents, then restore into a separate volume.

## Verify
Compare file counts and checksums, start the test service against the restored volume, and validate application-level data.

## Safety
A raw file copy may not be application-consistent for databases. Use database-native backup tools for database data and protect backup archives.