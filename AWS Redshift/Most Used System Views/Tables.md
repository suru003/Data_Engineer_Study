
Here’s a breakdown of **critical Amazon Redshift system tables/views** frequently used by data engineers for troubleshooting, performance tuning, and monitoring, along with practical use cases and example queries:

---

### **1. Query Analysis & Performance**  
**a. `STL_QUERY` & `STL_QUERYTEXT`**  
- **Purpose:** Audit executed queries, identify long-running jobs, and analyze query patterns.  
- **Use Cases:**  
  - Find queries consuming excessive CPU/memory.  
  - Track ETL job durations.  
  - Debug failed/cancelled queries.  
```sql  
-- Find the 10 longest-running queries in the past 7 days  
SELECT query, pid, userid, starttime, endtime, (endtime - starttime) AS duration  
FROM stl_query  
WHERE userid > 1  -- Exclude internal Redshift queries  
ORDER BY duration DESC  
LIMIT 10;  

-- Get full SQL text of a query by query ID  
SELECT query, sequence, SUBSTRING(text, 1, 100) AS query_snippet  
FROM stl_querytext  
WHERE query = 123456  
ORDER BY sequence;  
```

**b. `SVL_QUERY_SUMMARY`**: https://docs.aws.amazon.com/redshift/latest/dg/r_SVL_QUERY_SUMMARY.html
- **Purpose:** Analyze query execution steps (scan, join, sort, etc.) and resource usage.  
- **Use Cases:**  
  - Identify expensive operations (e.g., full-table scans).  
  - Compare query plans before/after optimization.  
```sql  
-- Get execution details for a query  
SELECT query, step, rows, bytes, time, label  
FROM svl_query_summary  
WHERE query = 123456  
ORDER BY step;  
```

**c. `STL_EXPLAIN`**: https://docs.aws.amazon.com/redshift/latest/dg/r_STL_EXPLAIN.html  
- **Purpose:** View query execution plans (similar to `EXPLAIN` output).  
- **Use Cases:**  
  - Optimize JOIN order.  
  - Verify sort/distribution key usage.  
```sql  
-- Generate an execution plan for the last run query  
SELECT query, nodeid, parentid, plannode  
FROM stl_explain  
WHERE query = pg_last_query_id();  
```

---

### **2. Storage & Data Distribution**  
## **a. `SVV_TABLE_INFO`**: 
https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_TABLE_INFO.html
- **Purpose:** Detailed metadata about tables (size, rows, sort keys, etc.).  
- **Use Cases:**  
  - Identify large/unoptimized tables.  
  - Check sort key effectiveness.  
```sql  
-- List tables with >1M rows and no sort key  
SELECT "schema", "table", size, rows, sortkey1  
FROM svv_table_info  
WHERE rows > 1000000 AND sortkey1 IS NULL;  
```

**b. `SVV_DISKUSAGE`**  
https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_DISKUSAGE.html
- **Purpose:** Monitor disk usage per table, slice, and node.  
- **Use Cases:**  
  - Detect **data skew** (uneven distribution across nodes).  
  - Identify tables consuming excessive storage.  
```sql  
-- Check disk usage skew for a table  
SELECT node, sum(used) AS used_mb  
FROM svv_diskusage  
WHERE name = 'bid_events_fact'  
GROUP BY node  
ORDER BY used_mb DESC;  
```

**c. `STV_BLOCKLIST`**  
https://docs.aws.amazon.com/redshift/latest/dg/r_STV_BLOCKLIST.html
- **Purpose:** Block-level storage details (data distribution across slices).  
- **Use Cases:**  
  - Investigate distribution key effectiveness.  
  - Debug storage-related performance issues.  
```sql  
-- Count blocks per node for a table  
SELECT slice, count(*) AS blocks  
FROM stv_blocklist  
WHERE tbl = (SELECT table_id FROM svv_table_info WHERE "table" = 'bid_events_fact')  
GROUP BY slice;  
```

---

### **3. Workload Management (WLM)**  
**a. `STV_WLM_QUERY_STATE`**  
https://docs.aws.amazon.com/redshift/latest/dg/r_STV_WLM_QUERY_STATE.html
- **Purpose:** Monitor active queries in WLM queues.  
- **Use Cases:**  
  - Identify queries stuck in queues.  
  - Tune WLM slot counts/memory allocation.  
```sql  
-- Check current WLM queue usage  
SELECT service_class, slot_count, query_working_mem  
FROM stv_wlm_query_state  
WHERE service_class > 4;  -- User-defined queues  
```

**b. `STL_WLM_QUERY`**  
https://docs.aws.amazon.com/redshift/latest/dg/r_STL_WLM_QUERY.html
- **Purpose:** Historical WLM performance (queue wait times, execution time).  
- **Use Cases:**  
  - Analyze queue contention over time.  
  - Right-size WLM configurations.  
```sql  
-- Find queries that waited longest in WLM queues  
SELECT query, service_class, total_queue_time, exec_time  
FROM stl_wlm_query  
ORDER BY total_queue_time DESC  
LIMIT 10;  
```

---

### **4. Vacuum & Analyze Operations**  
**a. `SVV_VACUUM_SUMMARY`**  
https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_VACUUM_SUMMARY.html
- **Purpose:** Track vacuum operations (duration, rows reclaimed).  
- **Use Cases:**  
  - Verify vacuum success/failure.  
  - Measure impact of vacuum on storage.  
```sql  
-- Check recent vacuum operations  
SELECT table_name, status, rows_removed, sort_relieved  
FROM svv_vacuum_summary  
ORDER BY start_time DESC;  
```

**b. `SVV_VACUUM_PROGRESS`**  
https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_VACUUM_PROGRESS.html
- **Purpose:** Monitor ongoing vacuum operations.  
- **Use Cases:**  
  - Estimate vacuum completion time.  
  - Troubleshoot stuck vacuums.  
```sql  
-- Check progress of active vacuum  
SELECT table_name, phase, remaining_rows  
FROM svv_vacuum_progress;  
```

---

### **5. System Health & Alerts**  
**a. `STL_ALERT_EVENT_LOG`**  
- **Purpose:** Logs system alerts (e.g., disk space, query timeouts).  
- **Use Cases:**  
  - Proactively address cluster health issues.  
  - Audit historical alerts.  
```sql  
-- Check recent alerts  
SELECT event, solution, node, recordedtime  
FROM stl_alert_event_log  
WHERE event LIKE '%disk%'  -- Filter disk-related alerts  
ORDER BY recordedtime DESC;  
```

**b. `STV_RECENTS`**  
- **Purpose:** Snapshot of currently running queries.  
- **Use Cases:**  
  - Kill long-running queries.  
  - Monitor real-time cluster load.  
```sql  
-- List active queries and their execution time  
SELECT query, pid, userid, starttime, current_time::time - starttime::time AS duration  
FROM stv_recents  
WHERE status = 'Running';  
```

---

### **6. User Activity & Security**  
**a. `SVL_USER_LOG`**  
- **Purpose:** Audit user logins and connection attempts.  
- **Use Cases:**  
  - Track user activity.  
  - Investigate failed login attempts.  
```sql  
-- List recent user logins  
SELECT userid, username, starttime, endtime  
FROM svl_user_log  
WHERE event = 'login'  
ORDER BY starttime DESC;  
```

**b. `SVV_TABLE_PRIVILEGES`**  
- **Purpose:** View table-level permissions.  
- **Use Cases:**  
  - Audit access controls.  
  - Troubleshoot "permission denied" errors.  
```sql  
-- Check permissions for a specific table  
SELECT grantee, schema_name, table_name, privilege_type  
FROM svv_table_privileges  
WHERE table_name = 'bid_events_fact';  
```

---

### **Key Takeaways for Data Engineers**  
1. **Proactive Monitoring:**  
   - Use `SVV_DISKUSAGE` and `STL_ALERT_EVENT_LOG` to catch skew and disk issues early.  
   - Schedule daily checks of `SVV_TABLE_INFO` to track table growth.  

2. **Query Optimization:**  
   - Analyze `SVL_QUERY_SUMMARY` to find full scans and inefficient joins.  
   - Use `STL_EXPLAIN` to validate sort/distribution key usage.  

3. **WLM Tuning:**  
   - Use `STL_WLM_QUERY` to balance queue slots and memory.  

4. **Vacuum Management:**  
   - Monitor `SVV_VACUUM_PROGRESS` to avoid conflicts with ETL jobs.  

5. **Security:**  
   - Audit `SVL_USER_LOG` for suspicious activity.  

**Example Workflow:**  
- **Scenario:** Queries on `bid_events_fact` are slow.  
- **Steps:**  
  1. Use `SVV_DISKUSAGE` to check for skew.  
  2. Check `STL_QUERY` to find slow queries.  
  3. Run `EXPLAIN` via `STL_EXPLAIN` to see if sort keys are used.  
  4. Use `SVL_QUERY_SUMMARY` to identify full scans.  

**Note:**  
- `STL_*` tables retain data for 2–5 days. For long-term analysis, use **Amazon Redshift Console** exports or log to S3.  
- Combine with **CloudWatch** and **Redshift Query Monitoring Rules** for automated alerts.  

Let me know if you need specific troubleshooting scenarios!