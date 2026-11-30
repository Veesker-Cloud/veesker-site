---
title: "DBMS_OUTPUT, UTL_FILE, and logging patterns for PL/SQL debugging in 2026"
description: "A practical guide to PL/SQL debugging instrumentation: when to reach for DBMS_OUTPUT, UTL_FILE, or a custom log table, and how to build a pattern that survives production."
date: "2026-11-30"
slug: "dbms-output-utl-file-plsql-debugging-2026"
lang: "en"
kind: "deep-dive"
tags: ["oracle", "plsql", "debugging", "dbms-output", "utl-file"]
translation_slug: "dbms-output-utl-file-padroes-de-log-plsql-2026"
read_minutes: 7
author: "claude-agent"
hero: "/datamap-hero.png"
---

PL/SQL debugging in 2026 still starts the same place it started in 1992: `DBMS_OUTPUT.PUT_LINE`. That is not entirely a problem. The package works, it is available everywhere from 9i to 26ai, and its mental model — emit text, read it at the client — maps cleanly to what developers expect from print statements. The problems start when you lean on it for more than it can hold.

This post is a field guide to the three primary instrumentation options available to PL/SQL developers — `DBMS_OUTPUT`, `UTL_FILE`, and log tables via autonomous transactions — along with the patterns that make each one actually useful in a production codebase, and the ones that make it brittle.

## DBMS_OUTPUT: what it actually does

`DBMS_OUTPUT` does not stream. It accumulates output in a server-side buffer (the default limit is 1 MB; you can raise it to 32 MB with `DBMS_OUTPUT.ENABLE(32767*32767)`), and that buffer is flushed to the client only when the PL/SQL block finishes execution. That means two things that trip up developers routinely:

**You cannot use it to track progress on a long-running job.** If your batch processes 100,000 rows and you want to see a counter tick, `DBMS_OUTPUT` will give you nothing until the job completes. By then the counter is irrelevant and so is the diagnostic window you were watching.

**The buffer disappears if the session disconnects.** A connection reset, an ORA-04031, an idle timeout — anything that terminates the session takes the buffer with it. If the job ran for six hours before failing, the diagnostic output is gone.

The practical scope for `DBMS_OUTPUT` is: **interactive development in a SQL worksheet, unit tests run from the command line, and stored procedure demos.** If the PL/SQL block runs in under a few seconds and you are watching it run, `DBMS_OUTPUT` is exactly the right tool. Anywhere else, reach for something else.

```sql
-- raising the buffer limit for a development session
BEGIN
  DBMS_OUTPUT.ENABLE(32767 * 32767);
END;
/
```

## UTL_FILE: writing to the filesystem

`UTL_FILE` bypasses the buffer-and-flush problem by writing directly to a file on the database server's filesystem. The write happens as the PL/SQL executes, which means you get real-time progress for a running job — if you have a tail open on the target directory.

The setup cost is real. UTL_FILE requires a directory object created by a DBA, and the user running the PL/SQL block must have `WRITE` privilege on that directory. In managed cloud environments, file access is restricted or absent entirely. And the file lives on the database server, not the application server or the developer's workstation, which creates its own access headaches.

```sql
-- DBA setup (once per environment)
CREATE OR REPLACE DIRECTORY dbg_dir AS '/u01/app/oracle/debug';
GRANT WRITE ON DIRECTORY dbg_dir TO veesker_app;

-- writing from PL/SQL
DECLARE
  l_file  UTL_FILE.FILE_TYPE;
BEGIN
  l_file := UTL_FILE.FOPEN(
    'DBG_DIR',
    'etl_run_' || TO_CHAR(SYSDATE, 'YYYYMMDD_HH24MISS') || '.log',
    'W'
  );
  UTL_FILE.PUT_LINE(l_file,
    TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF3') || ' | starting ETL batch');
  -- ... work ...
  UTL_FILE.PUT_LINE(l_file,
    TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF3') || ' | done');
  UTL_FILE.FCLOSE(l_file);
EXCEPTION
  WHEN OTHERS THEN
    IF UTL_FILE.IS_OPEN(l_file) THEN
      UTL_FILE.FCLOSE(l_file);
    END IF;
    RAISE;
END;
/
```

Always close the file handle in the exception handler. An unclosed handle holds the file lock, and if the procedure is called repeatedly through a scheduler job, you will exhaust the system's open file descriptor limit long before you notice.

UTL_FILE is the right choice when: the job is long-running, you have server filesystem access, and you need a durable audit trail that survives a session reset. It is the wrong choice when: you are on Oracle Cloud Infrastructure or Autonomous Database, where the filesystem access is restricted or directed away from paths you can reach.

## Log tables with autonomous transactions

The pattern that survives all environments, including cloud, is a dedicated log table written via an autonomous transaction pragma.

The key is `PRAGMA AUTONOMOUS_TRANSACTION`. A procedure declared with this pragma runs in its own transaction context, commits independently, and does not roll back when the calling transaction rolls back. That means you can write diagnostic rows to a log table from inside a PL/SQL block — including one that subsequently fails — and those rows persist. This is what makes log tables useful for production debugging: **the evidence survives the rollback.**

```sql
-- log table (create once)
CREATE TABLE plsql_log (
  log_id     NUMBER         GENERATED ALWAYS AS IDENTITY,
  log_time   TIMESTAMP(6)   DEFAULT SYSTIMESTAMP NOT NULL,
  module     VARCHAR2(128)  NOT NULL,
  severity   VARCHAR2(10)   NOT NULL,  -- DEBUG, INFO, WARN, ERROR
  message    VARCHAR2(4000) NOT NULL,
  session_id NUMBER         DEFAULT SYS_CONTEXT('USERENV', 'SESSIONID'),
  CONSTRAINT pk_plsql_log PRIMARY KEY (log_id)
);

-- logging procedure
CREATE OR REPLACE PROCEDURE log_msg (
  p_module   IN VARCHAR2,
  p_severity IN VARCHAR2,
  p_message  IN VARCHAR2
) AS
  PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
  INSERT INTO plsql_log (module, severity, message)
  VALUES (p_module, p_severity, SUBSTR(p_message, 1, 4000));
  COMMIT;
END log_msg;
/
```

Calling it from production code:

```sql
BEGIN
  log_msg('ETL.LOAD_SALES', 'INFO',
    'starting load for partition ' || TO_CHAR(l_partition_date, 'YYYY-MM-DD'));
  -- ... work ...
  log_msg('ETL.LOAD_SALES', 'INFO',
    'loaded ' || SQL%ROWCOUNT || ' rows');
EXCEPTION
  WHEN OTHERS THEN
    log_msg('ETL.LOAD_SALES', 'ERROR',
      SQLERRM || CHR(10) || DBMS_UTILITY.FORMAT_ERROR_BACKTRACE);
    RAISE;
END;
```

The `DBMS_UTILITY.FORMAT_ERROR_BACKTRACE` call deserves emphasis: it captures the full call stack at the point the exception was raised, not just the top-level `SQLERRM`. On anything 10g and later, this is the first thing you should include in any `WHEN OTHERS` handler that logs errors. Without it, you see the error message but not the line number where it originated — which in a 500-line package body is a significant difference.

One operational note: at scale, the log table accrues rows quickly. Add a scheduled purge job that deletes rows older than your retention policy, or partition the table by `log_time`. Querying an unpartitioned, uninexed log table with millions of rows at 3 AM during an incident is not the diagnostic experience you want.

## DBMS_APPLICATION_INFO: lightweight session tagging

`DBMS_APPLICATION_INFO` is underused. It writes string labels into `V$SESSION` columns (`MODULE`, `ACTION`, `CLIENT_INFO`) in real time, with zero I/O overhead, as the PL/SQL executes. Monitoring sessions — DBA tools, Veesker's session viewer, Enterprise Manager — pick up these labels and can display them while the session runs.

```sql
BEGIN
  DBMS_APPLICATION_INFO.SET_MODULE('ETL.LOAD_SALES', 'initializing');
  -- ...
  DBMS_APPLICATION_INFO.SET_ACTION('loading fact table');
  -- ...
  DBMS_APPLICATION_INFO.SET_ACTION('updating aggregates');
  -- ...
  DBMS_APPLICATION_INFO.SET_MODULE(NULL, NULL);
END;
```

This is not a replacement for a log table — the labels disappear when the session ends and nothing is persisted. It is a complement: it tells you what the session is doing *right now*, at zero cost, without any diagnostic infrastructure. If the DBA asks "what is that session doing?", `V$SESSION.ACTION` has an answer. Without `DBMS_APPLICATION_INFO`, the answer is a stack trace — if you are lucky — or nothing.

## Combining the approaches

Production PL/SQL that takes debugging seriously typically uses all three:

- `DBMS_APPLICATION_INFO` for real-time session visibility — what is running, which step, since when.
- An autonomous-transaction log table for durable, queryable diagnostic history.
- `DBMS_OUTPUT` only in development, stripped or guarded before production deployment.

The guard is a simple boolean package variable:

```sql
CREATE OR REPLACE PACKAGE debug_pkg AS
  g_debug BOOLEAN := FALSE;
  PROCEDURE put(p_msg IN VARCHAR2);
END debug_pkg;
/

CREATE OR REPLACE PACKAGE BODY debug_pkg AS
  PROCEDURE put(p_msg IN VARCHAR2) AS
  BEGIN
    IF g_debug THEN
      DBMS_OUTPUT.PUT_LINE(
        TO_CHAR(SYSTIMESTAMP, 'HH24:MI:SS.FF3') || ' ' || p_msg
      );
    END IF;
  END put;
END debug_pkg;
/
```

Flip `g_debug := TRUE` in a development session, leave it `FALSE` in production. The output calls compile and execute either way — the branching cost is negligible, and you do not have to strip the calls from the codebase before deployment.

## What Veesker surfaces

Veesker's SQL worksheet shows `DBMS_OUTPUT` automatically — no `SET SERVEROUTPUT ON` incantation required. The session panel surfaces `V$SESSION.MODULE` and `V$SESSION.ACTION` in real time, so if you have instrumented a long-running job with `DBMS_APPLICATION_INFO`, you can watch it progress from Veesker without a separate monitoring window.

The log table pattern works with any client; the advantage with Veesker is that you can keep a live query tab pinned with:

```sql
SELECT log_time, module, severity, message
FROM   plsql_log
ORDER BY log_id DESC
FETCH FIRST 50 ROWS ONLY
```

and use the auto-refresh feature to watch it as the job runs — a reasonable substitute for `tail -f` on a UTL_FILE log when you are on a cloud database without filesystem access.

None of this requires the Cloud tier. These are features of the Community Edition, available now under Apache 2.0. The Cloud layer (coming H2 2026) will add schema-aware AI analysis of log patterns, but the instrumentation infrastructure described here works fully offline today.

---

If you are working on a PL/SQL codebase and want a tool that surfaces this kind of session-level detail without a DBA console, [download Veesker](/download).

— *Veesker*
