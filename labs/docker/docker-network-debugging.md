# Docker Network Debugging Lab

## Objective
Diagnose container-to-container and host-to-container connectivity.

## Practice
Inspect networks with `docker network ls` and `docker network inspect <network>`. Check container addresses, attached networks, published ports, DNS names, and service listeners.

## Tests
From a disposable client container, resolve the target service and connect to its internal port. Separately test the published host port.

## Record
Distinguish internal container port from host port mapping. Do not expose database ports publicly to solve an internal networking issue.