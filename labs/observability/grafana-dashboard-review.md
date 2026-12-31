# Grafana Dashboard Review Lab

## Objective
Create dashboards that support diagnosis rather than merely display many graphs.

## Checklist
- Start with service-level indicators: traffic, errors, latency, and saturation.
- Use consistent units, labels, and time ranges.
- Add links to logs, traces, and relevant runbooks.
- Avoid high-cardinality dimensions and expensive queries.
- Include ownership and dashboard purpose.

## Exercise
Build a dashboard for one service and simulate a latency increase. Confirm that panels help identify the affected dependency and that the dashboard remains responsive.