# CloudWatch Logs Insights Query Lab

## Objective
Investigate application errors using structured log queries.

## Exercise
1. Select a non-sensitive log group and a bounded time range.
2. Filter by error level, request ID, or service field.
3. Aggregate errors by time bin and exception type.
4. Compare query results with service metrics and incident timestamps.
5. Save a reusable query with a clear name and purpose.

## Good practice
Use structured fields, narrow time ranges, and explicit limits. Avoid querying or exporting sensitive values unnecessarily. Record the query, time window, and conclusion.