# TCP Troubleshooting Workflow Lab

## Objective
Separate DNS, routing, transport, and application-layer failures.

## Workflow
1. Resolve the target with `getent hosts <name>`.
2. Inspect routes using `ip route get <ip>`.
3. Check reachability and policy-approved probes.
4. Inspect sockets with `ss -tanp`.
5. Test the application endpoint with `curl -v --connect-timeout 5 <url>`.

## Record
Classify the failure as name resolution, route, firewall, handshake, listener, TLS, or application response. Avoid concluding that ping failure proves a service is down.