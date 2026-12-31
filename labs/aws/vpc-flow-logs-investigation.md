# VPC Flow Logs Investigation Lab

## Objective
Use network flow metadata to investigate connectivity without capturing packet payloads.

## Exercise
1. Enable flow logs for a test VPC, subnet, or network interface.
2. Select an approved destination and retention period.
3. Query accepted and rejected records for a test source/destination pair.
4. Correlate timestamps, ports, protocol, and interface with route tables and security controls.
5. Distinguish security-group/NACL rejection from missing routes or application listener issues.

## Record
Save the query and findings while avoiding unnecessary exposure of network metadata.