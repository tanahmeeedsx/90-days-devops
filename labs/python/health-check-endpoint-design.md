# Health Check Endpoint Design Lab

## Objective
Design health endpoints that distinguish process health from dependency readiness.

## Contract
A liveness check should answer whether the process can continue running. A readiness check should answer whether the instance can safely receive traffic. Keep dependency checks bounded and avoid exposing sensitive internals.

## Validate
Test startup, database outage, recovery, and shutdown behavior. Confirm failed readiness removes traffic without causing unnecessary restart loops.

## Record
Document endpoint semantics, timeout, status codes, and orchestrator integration.