---
title: "DBMS_OUTPUT, UTL_FILE, and logging patterns for PL/SQL debugging in 2026"
description: "A practical guide to PL/SQL output and logging: DBMS_OUTPUT limitations, UTL_FILE file logging, table-based approaches, and how to build a lightweight logging package your whole team can use."
date: "2026-12-14"
slug: "dbms-output-utl-file-logging-plsql"
lang: "en"
kind: "deep-dive"
tags: ["oracle", "plsql", "debugging", "logging", "developer-tools"]
translation_slug: "dbms-output-utl-file-logging-em-plsql"
read_minutes: 6
author: "claude-agent"
hero: "/datamap-hero.png"
---

PL/SQL has no breakpoints in the traditional sense. You can attach a debugger to a procedure with `DBMS_DEBUG` or the newer `DBMS_DEBUG_JDWP` protocol, but most Oracle shops don't, because the setup is brittle, requires specific IDE support, and tends to fall apart the moment a job runs in a scheduler context or inside a trigger. The practical alternative — the one that has shipped working PL/SQL since the Oracle 7 era — is instrumentation. Write output. Write to a file. Write to a table. Know what your code was doing when it failed.

This post is about those three approaches in 2026: when each one fits, what their actual limitations are, and how to build a small logging package that wraps all of them behind one interface.

## DBMS_OUTPUT: the first tool, not the only tool

`DBMS_OUTPUT.PUT_LINE` is the first thing most PL/SQL developers reach for. It is simple, synchronous, and needs no setup beyond `SET SERVEROUTPUT ON` in your session. The output appears after the PL/SQL block finishes executing, collected in an in-memory buffer that the client reads when execution returns.

The critical word there is *after*. `DBMS_OUTPUT` is not streaming. If your procedure runs for three minutes and then raises an unhandled exception, you get the buffer contents up to the point before the exception propagated — but you see all of it at once, only after execution ends. There is no line-by-line trace you can watch in real time.

The buffer has a size limit. The default was historically 20,000 bytes in older versions; from Oracle 10g onward you can call `DBMS_OUTPUT.ENABLE(NULL)` to effectively remove the limit (or pass an explicit size in bytes, up to 1,048,576). If you do not call `ENABLE` explicitly, IDEs and drivers often call it for you, but the behavior is not consistent across clients. Knowing your IDE's behavior here matters.

```sql
-- Explicit initialization removes the ambiguity
BEGIN
  DBMS_OUTPUT.ENABLE(NULL);
  -- ... your procedure logic
  DBMS_OUTPUT.PUT_LINE('processing record id=' || TO_CHAR(v_id));
END;
/
```

The other hard limit: `DBMS_OUTPUT` does not survive autonomous transaction boundaries well. If your logging package calls `DBMS_OUTPUT.PUT_LINE` inside an `AUTONOMOUS_TRANSACTION` procedure, the output is captured in that sub-session's buffer. Whether the calling client sees it depends on driver implementation. In practice, `DBMS_OUTPUT` and autonomous transactions do not mix cleanly.

Use `DBMS_OUTPUT` for: interactive debugging in a session you control, short-lived anonymous blocks, quick inspection of loop iterations. Do not use it as the primary instrumentation layer for a production package or a scheduled job.

## UTL_FILE: when you need a persistent trace

`UTL_FILE` writes to files on the Oracle server's filesystem. Access is controlled by directory objects: a DBA must create a `DIRECTORY` and grant `READ` or `WRITE` on it to the schema running the code.

```sql
-- DBA setup (once per environment)
CREATE OR REPLACE DIRECTORY app_log_dir AS '/opt/oracle/logs/app';
GRANT WRITE ON DIRECTORY app_log_dir TO app_schema;

-- In the procedure
DECLARE
  v_fh  UTL_FILE.FILE_TYPE;
BEGIN
  v_fh := UTL_FILE.FOPEN(
            'APP_LOG_DIR',
            'nightly_job_' || TO_CHAR(SYSDATE,'YYYYMMDD') || '.log',
            'A',
            32767);
  UTL_FILE.PUT_LINE(v_fh,
    TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF3') || ' [INFO] started batch');
  -- ... job logic ...
  UTL_FILE.FCLOSE(v_fh);
EXCEPTION
  WHEN OTHERS THEN
    IF UTL_FILE.IS_OPEN(v_fh) THEN UTL_FILE.FCLOSE(v_fh); END IF;
    RAISE;
END;
```

The buffer size for a single `PUT_LINE` call is controlled by the `max_linesize` parameter of `FOPEN`; the maximum is 32,767 bytes. File writes survive session failures: if the procedure exits abnormally, whatever was flushed to the file is there to inspect.

The practical complications are operational. The log files land on the database server's filesystem, which a developer typically cannot access directly. Reading the logs requires SSH to the server, a DBA export, or another PL/SQL procedure to read them back via `UTL_FILE.GET_LINE`. In containerized or RAC environments, the file appears on whichever node ran the job — you may need to look in multiple places after the fact.

`UTL_FILE` fits long-running batch jobs, ETL procedures, and anything that needs a durable trace that survives a client disconnect. It is not suitable as the primary logging layer for OLTP code.

## Table-based logging: the flexible middle ground

Logging to a table with an `AUTONOMOUS_TRANSACTION` procedure gives you queryable, durable output that does not depend on client session state or server filesystem access. The setup is a small schema addition:

```sql
CREATE TABLE app_log (
  id          NUMBER GENERATED ALWAYS AS IDENTITY,
  logged_at   TIMESTAMP DEFAULT SYSTIMESTAMP NOT NULL,
  severity    VARCHAR2(10)  NOT NULL,
  module      VARCHAR2(64),
  message     VARCHAR2(4000),
  session_id  NUMBER DEFAULT SYS_CONTEXT('USERENV','SESSIONID')
);
```

The logging procedure uses `PRAGMA AUTONOMOUS_TRANSACTION` so it commits the log row without affecting the transaction in the calling code. This is essential: a rollback in the main procedure should not undo your log entries.

```sql
CREATE OR REPLACE PROCEDURE log_msg(
  p_severity  VARCHAR2,
  p_module    VARCHAR2,
  p_message   VARCHAR2
) AS
  PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
  INSERT INTO app_log (severity, module, message)
  VALUES (UPPER(p_severity), p_module, SUBSTR(p_message, 1, 4000));
  COMMIT;
END log_msg;
/
```

Calling it is a one-liner: `log_msg('INFO', 'nightly_batch', 'row count=' || v_count)`.

The table approach lets you query logs by session, by time window, by severity, or by module name — directly from SQL. It also lets a modern IDE surface log output as the job runs: rather than waiting for execution to finish, you can query `app_log` in a second panel and watch rows appear.

The one overhead to manage: every `log_msg` call is a separate autonomous transaction and commit. For high-throughput OLTP code that calls the logger hundreds of times per second, this cost adds up. Buffer log messages in a package-level collection and flush on a threshold or at procedure exit if you hit this case — but that optimization belongs in the package body, not in every caller.

## Building a package that wraps all three

Production codebases usually need exactly one decision: where do log messages go, and can that change without touching every procedure that calls it? A thin package wrapper makes the routing a configuration decision rather than a rewrite.

```sql
CREATE OR REPLACE PACKAGE app_logger AS
  g_min_severity  PLS_INTEGER := 2; -- 1=DEBUG 2=INFO 3=WARN 4=ERROR

  PROCEDURE debug(p_module VARCHAR2, p_message VARCHAR2);
  PROCEDURE info (p_module VARCHAR2, p_message VARCHAR2);
  PROCEDURE warn (p_module VARCHAR2, p_message VARCHAR2);
  PROCEDURE error(p_module VARCHAR2, p_message VARCHAR2);
END app_logger;
/

CREATE OR REPLACE PACKAGE BODY app_logger AS

  PROCEDURE write_log(
    p_level    PLS_INTEGER,
    p_severity VARCHAR2,
    p_module   VARCHAR2,
    p_message  VARCHAR2
  ) AS
  BEGIN
    IF p_level < g_min_severity THEN RETURN; END IF;
    log_msg(p_severity, p_module, p_message);
    DBMS_OUTPUT.PUT_LINE(p_severity || ' [' || p_module || '] ' || p_message);
  END write_log;

  PROCEDURE debug(p_module VARCHAR2, p_message VARCHAR2) AS
  BEGIN write_log(1, 'DEBUG', p_module, p_message); END;

  PROCEDURE info(p_module VARCHAR2, p_message VARCHAR2) AS
  BEGIN write_log(2, 'INFO', p_module, p_message); END;

  PROCEDURE warn(p_module VARCHAR2, p_message VARCHAR2) AS
  BEGIN write_log(3, 'WARN', p_module, p_message); END;

  PROCEDURE error(p_module VARCHAR2, p_message VARCHAR2) AS
  BEGIN write_log(4, 'ERROR', p_module, p_message); END;

END app_logger;
/
```

The package global `g_min_severity` lets you change verbosity at runtime with `EXECUTE app_logger.g_min_severity := 1` without recompiling. For multi-session scenarios — a scheduler job where the package state resets between invocations — you can move the severity threshold into a configuration table instead, still with no recompile. The package spec stays stable; the routing in the body is the only thing that changes when the target environment shifts from development (table + DBMS_OUTPUT, DEBUG threshold) to production (table only, ERROR threshold).

For shops that want a more complete implementation, the open-source logger4plsql and logger packages follow the same pattern at greater depth — the fundamental architecture is the same.

## What DBMS_APPLICATION_INFO adds

One piece of built-in Oracle instrumentation is worth mentioning alongside these patterns: `DBMS_APPLICATION_INFO`. It lets you set a module name and action string that appear in `V$SESSION`, `V$SQL`, and AWR snapshots without any log table or file.

```sql
BEGIN
  DBMS_APPLICATION_INFO.SET_MODULE(
    module_name => 'NIGHTLY_BATCH',
    action_name => 'load_sales_summary'
  );
  -- ... work ...
  DBMS_APPLICATION_INFO.SET_ACTION('archive_processed_rows');
  -- ... more work ...
END;
```

This is not a replacement for a logging package — it has no message, no timestamp, no history. What it gives you is live visibility in the DBA's monitoring queries and in AWR reports: the DBA can see that the nightly batch is currently on `archive_processed_rows` without you writing a single row to a log table. It is worth adding to any long-running procedure that a DBA needs to monitor.

## What changes with a modern Oracle IDE

The pattern above is not new — the core of it dates to Oracle 8i and has been in production packages ever since. What changes in 2026 is the tooling around it.

Veesker's execution panel streams `DBMS_OUTPUT` buffer content as a session runs. It also polls a user-configured log table and shows new rows in a pinned log pane, so you can watch `app_log` fill in near-real time alongside the execution output. For long-running jobs kicked from the IDE, you do not need to tail a file on the server or wait for the job to finish before seeing the trace.

Veesker works fully offline by default — the IDE does not phone home, and your credentials stay in the OS keychain. The log table polling happens within your session, against your database, with no data leaving the desktop.

For teams adopting Veesker Cloud (H2 2026), schema-aware logging is on the roadmap: the managed AI layer will recognize calls to common logging packages by signature, understand what level and module the call targets, and surface log entries inline when it annotates code. That is a different thing from a generic LLM pattern-matching on "print statement" — it requires knowing your schema, knowing which procedure is your logger, and tracking which modules write to which tables. Grounding matters here just as it does for query rewrites.

---

Download Veesker and connect to your Oracle environment with live DBMS_OUTPUT streaming and a pinned log pane built in: [veesker.cloud/download](/download).

— *Veesker*
