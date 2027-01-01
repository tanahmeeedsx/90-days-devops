# AWS Route Table Troubleshooting Lab

## Objective
Trace a subnet's expected network path.

## Workflow
Identify the subnet's associated route table, inspect longest-prefix matching, and verify the target exists and is healthy. Review local, NAT gateway, internet gateway, transit gateway, and VPC endpoint routes as applicable.

## Validate
Use a disposable test instance and approved connection probes. Correlate route configuration with security groups, NACLs, and host firewall rules.

## Record
Document source subnet, destination, selected route, next hop, and remaining controls.