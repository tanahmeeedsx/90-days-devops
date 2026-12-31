# DNS Resolution Debugging Lab

## Objective
Separate DNS lookup failures from routing, firewall, and application failures.

## Commands
```bash
getent hosts <hostname>
dig <hostname>
resolvectl status
cat /etc/resolv.conf
```

## Exercise
Compare resolution through the system resolver and a known approved resolver. Inspect search domains, record type, TTL, and DNS server reachability. Use `ip route` and `nc -vz <host> <port>` only after confirming the resolved address.

## Record
Capture the hostname, resolver, returned records, TTL, test time, and whether the issue is reproducible. Do not change system DNS settings until the intended resolver configuration is understood.