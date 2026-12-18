# Slow MySQL Query in Performance Schema

In a one-hour window, a catalog query ran 20 times and accumulated 328 seconds of statement time. In the previous hour it ran 40 times but accumulated only 152 seconds. Did the query get slower, or did it start processing larger catalogs?

*All query labels and numbers below are synthetic. This is a diagnostic example, not a benchmark.*

## 1. Take three snapshots

Start with two equal windows: capture **T0**, **T1** one hour later, and **T2** one hour after that. Ideally, cover one quiet hour and one busy hour. If either window misses the workload you care about, repeat the same schedule on a comparable day or bracket a specific batch run.

Run this read-only query on the same MySQL instance for each capture. Replace `catalog_demo` with your schema and save each result separately.

```sql
SELECT
    UTC_TIMESTAMP() AS captured_at_utc,
    SCHEMA_NAME,
    DIGEST,
    DIGEST_TEXT,
    FIRST_SEEN,
    CAST(COUNT_STAR AS CHAR) AS executions,
    CAST(SUM_TIMER_WAIT AS CHAR) AS total_time_ps,
    CAST(SUM_ROWS_EXAMINED AS CHAR) AS rows_examined,
    CAST(SUM_CREATED_TMP_DISK_TABLES AS CHAR) AS disk_temp_tables
FROM performance_schema.events_statements_summary_by_digest
WHERE SCHEMA_NAME = 'catalog_demo'
  AND DIGEST IS NOT NULL
ORDER BY DIGEST;
```

Don't limit the capture to the lifetime top 10: a query causing trouble now can be buried in historical totals. Export large counters as strings to preserve precision, and don't reset them between captures.

## 2. Calculate what happened inside each window

Match rows by schema and digest. For each window, subtract the earlier counters from the later counters:

- **Executions:** change in `COUNT_STAR`.
- **Total seconds:** change in `SUM_TIMER_WAIT` ÷ 1,000,000,000,000.
- **Seconds per execution:** total seconds ÷ executions.
- **Rows examined per execution:** change in `SUM_ROWS_EXAMINED` ÷ executions.

If a digest is missing from either snapshot, `FIRST_SEEN` changed, or a counter decreased, mark it as not comparable. If both snapshots contain a valid row and the execution count didn't change, report zero executions and no per-call average. Summed statement time can include overlapping executions; it isn't CPU time or downtime.

## 3. Pick one query to investigate

Rank by **total statement time added during the window**. Then use frequency and cost per call to decide what to investigate.

| Query | Busy-hour calls | Total time | Mean per call |
| --- | ---: | ---: | ---: |
| Catalog attributes | 20 | 328 s | 16.4 s |
| Inventory lookup | 1,200 | 180 s | 150 ms |
| Archive export | 1 | 20 s | 20 s |

I'd start with **Catalog attributes**: it used the most statement time in this window, even though the export was slower per call.

| Catalog query | Small catalogs (2 s/call) | Large catalogs (20 s/call) | Total | Mean |
| --- | ---: | ---: | ---: | ---: |
| First hour | 36 | 4 | 152 s | 3.8 s |
| Second hour | 4 | 16 | 328 s | 16.4 s |

In this example, **the input mix changed, not the cost within each group**. Performance Schema groups statements by digest, so the two aggregate snapshots alone can't tell you which inputs caused the change.

## 4. Validate an optimization

On staging, use the same representative small and large inputs for both the original query and one candidate change. Start with a warm-up and five measured runs per input and variant, alternating original and candidate. Compare median duration and rows examined. Five runs are a starting point, not a reliable p95 estimate.

Inspect the plan with `EXPLAIN`, then test one change at a time, such as a better index or a simpler join. Verify the same results and any ordering the caller relies on before considering a rollout.

References: [MySQL statement summary tables](https://dev.mysql.com/doc/refman/8.0/en/performance-schema-statement-summary-tables.html) · [MySQL EXPLAIN](https://dev.mysql.com/doc/refman/8.0/en/explain.html)