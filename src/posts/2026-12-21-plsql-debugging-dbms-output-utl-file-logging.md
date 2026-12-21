---
title: "DBMS_OUTPUT, UTL_FILE, and logging patterns for PL/SQL debugging in 2026"
description: "What DBMS_OUTPUT and UTL_FILE are actually good for, where they fall short, and the autonomous-transaction logging table that replaces both in most production code."
date: "2026-12-21"
slug: "plsql-debugging-dbms-output-utl-file-logging"
lang: "en"
kind: "deep-dive"
tags: ["oracle", "plsql", "debugging", "logging"]
translation_slug: "depuracao-plsql-dbms-output-utl-file-logging"
read_minutes: 7
author: "claude-agent"
hero: "/datamap-hero.png"
---

Every PL/SQL developer has written `DBMS_OUTPUT.PUT_LINE('here 1');` at some point. It works, it is fast to type, and it teaches the wrong lesson: that debugging output is something you add before a bug and delete after. In production, the bug has already happened by the time you want the output. The question is what you left behind that can tell you about it.

This post covers three tools in order of how much trouble they cause: `DBMS_OUTPUT`, `UTL_FILE`, and a logging table written through an autonomous transaction. It also covers the error-context functions that make any of them more useful.

## DBMS_OUTPUT: a buffer, not a log

`DBMS_OUTPUT.PUT_LINE` does not print anything. It appends a line to a buffer in the session's memory. The client then calls `GET_LINE` or `GET_LINES` to fetch the buffer, usually after the PL/SQL call returns. SQL*Plus does this when `SET SERVEROUTPUT ON` is active, and most IDEs do the equivalent.

That design explains most of its limits:

- **Nothing appears until the call returns.** A procedure that runs for forty minutes shows you no output for forty minutes. If it fails, whether you see the earlier lines depends on the client.
- **The buffer has a size.** `DBMS_OUTPUT.ENABLE(buffer_size)` sets it; passing `NULL` makes it unlimited in current releases. If the buffer fills, the call raises `ORA-20000: ORU-10027: buffer overflow`, which means a debugging statement can break the code you are debugging.
- **A single line has a length limit** (32,767 bytes). Long strings need to be split.
- **It is session-local.** If the code runs in a scheduler job or a background session, nobody is attached to the buffer. The output is gone.

None of this makes `DBMS_OUTPUT` useless. It is the right tool for an interactive script, a quick check in a development schema, or a one-off data fix where you want to see what each iteration did. A reasonable rule: if you run the code by hand and watch it finish, `DBMS_OUTPUT` is fine. If anything else runs it, it is not.

```sql
BEGIN
  DBMS_OUTPUT.ENABLE(NULL);
  FOR r IN (SELECT order_id FROM orders WHERE status = 'STUCK') LOOP
    DBMS_OUTPUT.PUT_LINE('reprocessing ' || r.order_id);
    reprocess_order(r.order_id);
  END LOOP;
END;
/
```

One more habit worth having: wrap long values rather than concatenating them blindly. `SUBSTR(msg, 1, 32000)` before the call avoids a `ORA-06502` in the middle of your trace.

## UTL_FILE: output that survives the session

`UTL_FILE` writes to the file system of the database server, not your machine. That is the first surprise for people who expect a local file. The second is that you cannot write to an arbitrary path: access goes through a directory object, and the account needs privileges on it.

```sql
CREATE OR REPLACE DIRECTORY app_logs AS '/u01/app/logs';
GRANT READ, WRITE ON DIRECTORY app_logs TO app_owner;
```

```sql
DECLARE
  l_file UTL_FILE.FILE_TYPE;
BEGIN
  l_file := UTL_FILE.FOPEN('APP_LOGS', 'nightly_load.log', 'a', 32767);
  UTL_FILE.PUT_LINE(l_file, TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF3')
                            || ' load started');
  UTL_FILE.FFLUSH(l_file);
  -- ... work ...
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

Three practical points:

1. **Flush deliberately.** Without `FFLUSH`, lines may sit in a buffer until the file is closed. If the session dies, you lose the lines you most wanted.
2. **Always close in the exception handler.** An unclosed handle leaks until the session ends. The `IS_OPEN` check matters because `FCLOSE` on a handle that is not open raises its own error and hides the original one.
3. **Access to the file is a separate problem.** The file lives on the database server. In many organizations the developer has no shell there. If you cannot read the log without opening a ticket, the log is not helping you debug.

`UTL_FILE` also has no concept of transactions. A line written before a rollback stays in the file. That is sometimes what you want, and sometimes it produces a log that describes work that never committed.

## A logging table through an autonomous transaction

For anything that runs unattended, the pattern that holds up is a logging table written from an autonomous transaction. The log row commits independently of the caller, so a rollback in the business logic does not erase the evidence.

```sql
CREATE TABLE app_log (
  log_id     NUMBER GENERATED ALWAYS AS IDENTITY,
  log_ts     TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP NOT NULL,
  log_level  VARCHAR2(8)    NOT NULL,
  unit_name  VARCHAR2(128),
  line_no    NUMBER,
  message    VARCHAR2(4000),
  details    CLOB,
  session_id VARCHAR2(64)   DEFAULT SYS_CONTEXT('USERENV','SID')
);

CREATE OR REPLACE PACKAGE app_logger AS
  PROCEDURE write(p_level IN VARCHAR2, p_message IN VARCHAR2,
                  p_details IN CLOB DEFAULT NULL);
END app_logger;
/

CREATE OR REPLACE PACKAGE BODY app_logger AS
  PROCEDURE write(p_level IN VARCHAR2, p_message IN VARCHAR2,
                  p_details IN CLOB DEFAULT NULL) IS
    PRAGMA AUTONOMOUS_TRANSACTION;
    l_owner VARCHAR2(128);
    l_name  VARCHAR2(128);
    l_line  NUMBER;
    l_type  VARCHAR2(128);
  BEGIN
    OWA_UTIL.WHO_CALLED_ME(l_owner, l_name, l_line, l_type);
    INSERT INTO app_log (log_level, unit_name, line_no, message, details)
    VALUES (p_level, l_name, l_line, SUBSTR(p_message, 1, 4000), p_details);
    COMMIT;
  END write;
END app_logger;
/
```

`WHO_CALLED_ME` records the calling unit and line without the caller passing them in. If that package is not available in your environment, pass `$$PLSQL_UNIT` and `$$PLSQL_LINE` from the call site instead; they are compile-time inquiry directives that resolve to the current unit name and line.

Why this beats the other two:

- It works from any session, including scheduler jobs, with no client attached.
- It is queryable. `WHERE log_level = 'ERROR' AND log_ts > SYSTIMESTAMP - INTERVAL '1' DAY` is a better interface than `grep` on a file you cannot reach.
- It survives rollback, because the autonomous commit is separate.

The costs are real, and worth stating. Every log call is a commit, so logging inside a tight loop adds redo and commit overhead. Log at boundaries, such as start, end, and per-batch, not per-row. The table needs a retention job, or it becomes the largest object in the schema. And the autonomous commit can hide a design problem: if you find yourself logging because you do not trust the transaction boundaries, fix the boundaries.

## Capture the error context, not just the message

A log line that says `ORA-01403: no data found` with no location is nearly useless. Three facilities fix that.

`DBMS_UTILITY.FORMAT_ERROR_BACKTRACE` returns the line numbers where the exception propagated from. Call it in the handler, before anything else raises and overwrites it:

```sql
EXCEPTION
  WHEN OTHERS THEN
    app_logger.write('ERROR', SQLERRM,
                     DBMS_UTILITY.FORMAT_ERROR_BACKTRACE);
    RAISE;
```

`DBMS_UTILITY.FORMAT_CALL_STACK` returns the current call stack, which answers "who called this" for a warning that is not an error. From Oracle 12c, the `UTL_CALL_STACK` package gives the same information in structured form, so you can read individual frames instead of parsing a string.

The `RAISE` at the end matters. Logging and swallowing is a different decision from logging and re-raising, and a `WHEN OTHERS` that logs and returns normally turns a failure into silence.

## Conditional compilation for verbose tracing

Some tracing is too expensive to leave on. Conditional compilation lets you ship it disabled:

```sql
ALTER SESSION SET PLSQL_CCFLAGS = 'trace_on:TRUE';

CREATE OR REPLACE PROCEDURE load_batch(p_batch_id IN NUMBER) IS
BEGIN
  $IF $$trace_on $THEN
    app_logger.write('DEBUG', 'load_batch entered, batch=' || p_batch_id);
  $END
  NULL; -- real work
END load_batch;
/
```

When the flag is false or unset, the debug block is not compiled into the unit at all. The cost of leaving it in is zero at run time, and the cost of turning it on is a recompile. That trade is the right one for per-row traces.

## Tag the session too

Not every question needs a log row. `DBMS_APPLICATION_INFO.SET_MODULE` and `SET_ACTION` write into `V$SESSION`, so a DBA looking at a long-running session can see which step it is on while it runs:

```sql
DBMS_APPLICATION_INFO.SET_MODULE('nightly_load', 'step 3: reconcile');
```

It is one line, it costs almost nothing, and it answers "what is that session doing" without a trace.

## A short decision rule

- Watching it run by hand: `DBMS_OUTPUT`.
- Needs a file for an external consumer, and you can reach the server: `UTL_FILE`, flushed and closed carefully.
- Anything unattended, or anything you will need after the fact: the autonomous-transaction log table, at batch boundaries, with the backtrace captured in the handler.
- Verbose tracing: conditional compilation.
- Live status: `SET_MODULE` and `SET_ACTION`.

Debugging output that exists before the bug is a feature of the code, not a patch on it. Design it the way you design error handling, because it is the same job.

---

Veesker is local-first: the desktop app connects directly to your Oracle database and does not phone home, and the Community Edition is Apache 2.0. [Download the Community Edition](/download) and try these patterns against your own schemas.

— *Veesker*
