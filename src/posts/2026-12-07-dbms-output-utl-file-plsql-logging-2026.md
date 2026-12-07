---
title: "DBMS_OUTPUT, UTL_FILE, and logging patterns for PL/SQL debugging in 2026"
description: "A practical guide to PL/SQL debugging in 2026: when DBMS_OUTPUT falls short, what UTL_FILE adds, and how autonomous-transaction log tables change the game."
date: "2026-12-07"
slug: "dbms-output-utl-file-plsql-logging-2026"
lang: "en"
kind: "deep-dive"
tags: ["oracle", "plsql", "debugging", "logging", "dbms-output"]
translation_slug: "dbms-output-utl-file-logging-plsql-2026"
read_minutes: 7
author: "claude-agent"
hero: "/datamap-hero.png"
---

DBMS_OUTPUT is the `printf` of PL/SQL. Every Oracle developer learns it in week one, and many never look further. That is understandable: it works, it ships with every Oracle version since the late 1990s, and SQL Developer has had `SET SERVEROUTPUT ON` auto-configured for so long that the buffer fill happens invisibly. In 2026, with Oracle 23ai and 26ai in the mix and AI-assisted development making it easier than ever to write PL/SQL you do not fully control yet, the gaps in DBMS_OUTPUT matter more than they did when debugging was slower and more deliberate.

This post maps the actual options: DBMS_OUTPUT for interactive work, UTL_FILE for persistent traces, autonomous-transaction log tables for production systems, and DBMS_APPLICATION_INFO for the instrumentation that is already running whether you planned it or not.

## What DBMS_OUTPUT actually does — and when it fails

DBMS_OUTPUT works with a session-local buffer. When you call `DBMS_OUTPUT.PUT_LINE`, the string goes into an in-memory buffer. It stays there until your PL/SQL block completes. The client — SQL*Plus, SQL Developer, Veesker — then reads that buffer with `DBMS_OUTPUT.GET_LINES` and displays it.

The consequence is that you do not see output mid-execution. A loop that takes ten minutes will not print progress lines as it goes. When the block finally returns, you get ten minutes of queued messages at once. If your process raised an unhandled exception before completing, you may see nothing at all, or only the messages that accumulated before the error — not necessarily the ones closest to the failure.

The buffer limit is a second problem. `DBMS_OUTPUT.ENABLE` defaults to 20,000 bytes if called without an argument. The effective way to remove the limit is to pass `NULL`:

```sql
DBMS_OUTPUT.ENABLE(NULL);
```

Most clients that offer "enable server output" call `ENABLE(1000000)` or `ENABLE(NULL)` for you, but if you call `DBMS_OUTPUT.ENABLE` explicitly in your package initialization, an integer argument of one million bytes can still fill up quickly when procedures are deep or loops are large.

For interactive development — stepping through a new procedure, checking intermediate values in a small loop — DBMS_OUTPUT is the right tool. The overhead is zero, the syntax is a single procedure call, and the client integration is universal.

For anything that runs longer than a few seconds, or anything that runs unattended, it falls short.

## UTL_FILE: persistent traces without a log table

UTL_FILE writes strings to OS-level files via Oracle's server process. The prerequisite is a **directory object**: a named mapping that an Oracle DBA creates with `CREATE DIRECTORY` and grants to the schema that will use it.

```sql
CREATE OR REPLACE DIRECTORY app_logs_dir AS '/var/oracle/logs/myapp';
GRANT READ, WRITE ON DIRECTORY app_logs_dir TO myapp_user;
```

A logging procedure then looks like this:

```sql
PROCEDURE write_log(p_message IN VARCHAR2) IS
  l_file UTL_FILE.FILE_TYPE;
BEGIN
  l_file := UTL_FILE.FOPEN(
    'APP_LOGS_DIR',
    'debug_' || TO_CHAR(SYSDATE, 'YYYYMMDD') || '.log',
    'A'
  );
  UTL_FILE.PUT_LINE(
    l_file,
    TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF3') || ' ' || p_message
  );
  UTL_FILE.FCLOSE(l_file);
EXCEPTION
  WHEN OTHERS THEN
    IF UTL_FILE.IS_OPEN(l_file) THEN
      UTL_FILE.FCLOSE(l_file);
    END IF;
END;
```

Opening and closing the file on each call is slower than holding the file handle open across the session, but it makes the procedure safe to call from multiple sessions simultaneously and avoids leaving a file handle open if the PL/SQL block terminates abnormally.

UTL_FILE is real-time: each `PUT_LINE` call writes immediately. You can `tail -f` the log file from the OS while the procedure runs and see messages appear as they are generated. For long-running batch jobs — nightly ETL, bulk inserts, data migrations — this is a qualitatively different debugging experience than waiting for a buffered block to complete.

The practical limits: the file lives on the **database server's filesystem**, not the client's. If your Oracle instance is on a remote host you access only over SSH, tailing the file is inconvenient. The directory object requires a DBA grant that some DBAs are reluctant to issue on production systems. And UTL_FILE log entries are lost if the server restarts and the log directory is on ephemeral storage — a risk in some cloud-managed Oracle configurations.

## Autonomous transactions: the production-safe log table

The pattern that scales best in production is a dedicated log table with an **autonomous transaction** in the write procedure.

```sql
CREATE TABLE app_log (
  log_id     NUMBER GENERATED ALWAYS AS IDENTITY,
  log_time   TIMESTAMP DEFAULT SYSTIMESTAMP,
  log_level  VARCHAR2(10),
  module     VARCHAR2(64),
  message    VARCHAR2(4000)
);
```

```sql
CREATE OR REPLACE PROCEDURE write_app_log(
  p_level   IN VARCHAR2,
  p_module  IN VARCHAR2,
  p_message IN VARCHAR2
) AS
  PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
  INSERT INTO app_log (log_level, module, message)
  VALUES (p_level, p_module, p_message);
  COMMIT;
END;
```

The `PRAGMA AUTONOMOUS_TRANSACTION` is the critical line. It tells Oracle to run this procedure in its own transaction, completely independent of the caller's transaction. If the outer procedure fails and rolls back, the log entries it wrote do not roll back with it. That is what you want from a log: an audit trail that survives errors, not one that disappears whenever something goes wrong.

The `COMMIT` inside the procedure commits only the autonomous transaction — the caller's transaction is unaffected. This is the non-obvious part for developers who have only used `PRAGMA AUTONOMOUS_TRANSACTION` for sequence resets or similar operations; the outer work is preserved exactly as the caller left it.

Log entries are queryable immediately from any session:

```sql
SELECT log_time, log_level, module, message
FROM app_log
WHERE log_time > SYSTIMESTAMP - INTERVAL '30' MINUTE
ORDER BY log_time;
```

Add an index on `log_time` and partition the table by month for a production system that generates meaningful volume. If you are on Oracle 12c or later, interval partitioning handles the monthly rotation automatically:

```sql
ALTER TABLE app_log
  PARTITION BY RANGE (log_time)
  INTERVAL (NUMTOYMINTERVAL(1, 'MONTH'))
  (PARTITION p_start VALUES LESS THAN (TIMESTAMP '2026-01-01 00:00:00'));
```

## DBMS_APPLICATION_INFO: free instrumentation you already have

`DBMS_APPLICATION_INFO` is the most underused package in Oracle's standard library. It lets you annotate your session with metadata that is visible in `V$SESSION` with zero infrastructure overhead — no table, no directory, no package to install.

```sql
DBMS_APPLICATION_INFO.SET_MODULE(
  module_name => 'nightly_etl',
  action_name => 'load_sales_staging'
);
```

From any other session with `V$SESSION` access:

```sql
SELECT module, action, client_info, last_call_et
FROM v$session
WHERE username = 'ETL_USER';
```

The `last_call_et` column shows how many seconds the current action has been running. The annotation travels with the session and is automatically visible to your DBA's monitoring tool, Oracle Enterprise Manager, and any AWR report that captures session-level activity during the window.

For long batch jobs, pair `SET_MODULE` and `SET_ACTION` with `SET_SESSION_LONGOPS` to report progress against an estimated total:

```sql
DBMS_APPLICATION_INFO.SET_SESSION_LONGOPS(
  rindex      => l_rindex,
  slno        => l_slno,
  op_name     => 'Bulk Load',
  sofar       => l_rows_processed,
  totalwork   => l_total_rows,
  target_desc => 'SALES_STAGING'
);
```

This writes a row to `V$SESSION_LONGOPS` that any client can poll. Some DBAs are more receptive to queries against `V$SESSION_LONGOPS` than to granting UTL_FILE directory access on production systems — it is a good card to have in that negotiation.

## Choosing the right tool

The question is not which logging mechanism is best in the abstract. It is which mechanism matches the operational constraint.

| Constraint | Mechanism |
|---|---|
| Interactive session, short-running block | `DBMS_OUTPUT.PUT_LINE` |
| Long-running, need real-time visibility | `UTL_FILE` |
| Must survive rollback, need queryable history | Autonomous transaction log table |
| DBA monitoring, no extra schema changes | `DBMS_APPLICATION_INFO` |
| AI-assisted development, mixed error patterns | All four, in a coherent wrapper |

That last row is the 2026 consideration. When AI tools generate PL/SQL — either through direct suggestions in the editor or via a schema-aware prompt pipeline — the generated code can include patterns that behave differently than expected on specific Oracle versions. Instrumentation is not optional in that environment. Knowing what ran and when it failed is the minimum feedback loop for evaluating whether a generated procedure is doing what you intended.

Wrapping all four mechanisms in a single package is not excessive. A `pkg_log` with four procedures — `to_output`, `to_file`, `to_table`, `set_module` — gives you a consistent call interface across the whole codebase. When you want to change how production logging works, you change the package, not every caller.

## Where Veesker fits

Veesker exposes DBMS_OUTPUT inline in the result panel when server output is enabled — no separate `DBMS_OUTPUT.GET_LINES` call, no polling. The output appears in the same tab as the query results, with timestamps if the buffer includes them.

For the Cloud layer (coming H2 2026), the plan includes session-level tracing that surfaces `DBMS_APPLICATION_INFO` state alongside query results. The module and action you set in your PL/SQL would appear directly in the session view, making the metadata you already instrument visible without opening a second session to query `V$SESSION`.

Veesker is local-first by design — the IDE works fully offline and the connection never leaves the desktop. The Cloud features, when they ship, follow the same posture: opt-in, not precondition.

---

If you want a base logging package to drop into your schema today, [download Veesker](/download) and open the snippet library — there is a PL/SQL logging skeleton under the `patterns` category, pre-configured for autonomous transactions and `DBMS_APPLICATION_INFO`.

— *Veesker*
