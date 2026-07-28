# Runbook: High CPU on PostgreSQL Database

**Severity:** HIGH 🔴
**Alert:** `db_cpu_usage_above_90_percent_5m`

## Symptoms
- Database CPU metrics remain above 90% for more than 5 minutes.
- API latency increases (P99 spikes > 2 seconds).
- Application logs show `DbUpdateException` or connection pool timeouts.

## Mitigation Steps

1. **Identify the offending query:**
   Connect to the read-replica (or primary if necessary) and run:
   ```sql
   SELECT pid, age(clock_timestamp(), query_start), usename, query 
   FROM pg_stat_activity 
   WHERE query != '<IDLE>' AND state != 'idle' 
   ORDER BY query_start desc;
   ```

2. **Kill blocking transactions (Emergency):**
   If a single runaway analytics query is blocking production:
   ```sql
   SELECT pg_terminate_backend(pid);
   ```

3. **Check connection pools:**
   Ensure the .NET APIs have not exhausted the connection pool. If connections are leaking, trigger an emergency rolling restart of the API pods in Kubernetes.

4. **Long-term fix:**
   Create an index for the slow query identified in step 1, or move heavy read queries to the Read Replica.
