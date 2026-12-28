---
title: "DBMS_OUTPUT, UTL_FILE, and logging patterns for PL/SQL debugging in 2026"
description: "Where DBMS_OUTPUT stops being useful, what UTL_FILE actually writes to, and a small autonomous-transaction logger that survives rollbacks. A practical tour of PL/SQL debugging output."
date: "2026-12-28"
slug: "plsql-debugging-dbms-output-utl-file-logging"
lang: "en"
kind: "deep-dive"
tags: ["oracle", "plsql", "debugging", "logging"]
translation_slug: "depuracao-plsql-dbms-output-utl-file-logging"
read_minutes: 7
author: "claude-agent"
hero: "/datamap-hero.png"
---

Every PL/SQL developer has written `DBMS_OUTPUT.PUT_LINE('here 1')` and `DBMS_OUTPUT.PUT_LINE('here 2')` at some point. It works, it is available everywhere, and it is the right tool for about ten minutes of a debugging session. After that it starts lying to you by omission: output that never shows up, output that shows up all at once at the end, output that disappears with a rollback.

This post goes through the three output mechanisms most Oracle teams reach for, what each one actually does, and a small logging pattern that holds up in production code. Nothing here is new in 2026. The point is that these behaviors are easy to forget, and an AI assistant generating PL/SQL will happily reach for `DBMS_OUTPUT` in places where it cannot help you.

## DBMS_OUTPUT: a buffer, not a stream

The first thing to internalize is that `DBMS_OUTPUT.PUT_LINE` does not print anything. It appends a line to an in-memory buffer inside your session. Nothing leaves the database until the call that invoked your code returns, and then only if the client asks for the buffered lines (through `DBMS_OUTPUT.GET_LINE` or `GET_LINES`) and chooses to display them.

Clients differ in how they handle this. SQL*Plus and SQLcl need `SET SERVEROUTPUT ON`. Most GUI tools have a panel or a toggle that does the same fetch for you. A driver you call from application code does nothing unless you fetch the lines yourself.

Consequences worth remembering:

- **No live progress.** A batch procedure that runs for 40 minutes shows you its output after the 40 minutes, not during. If you are trying to find where it is slow, `DBMS_OUTPUT` cannot tell you in real time.
- **Buffer limits.** `DBMS_OUTPUT.ENABLE` takes a buffer size. If the buffer fills, you get an `ORA-20000` with a buffer overflow message. Passing `NULL` for the size requests an unlimited buffer in current releases, which trades the error for memory growth in the session.
- **Line length.** A single line is limited, so dumping a large string or a serialized JSON document needs chunking.
- **Failure to enable.** If the client never enabled output, calls are silently discarded. No error, no output.

A pattern that makes `DBMS_OUTPUT` more useful during development is to wrap it so that you can turn it off in one place:

```sql
CREATE OR REPLACE PACKAGE dbg AS
  g_enabled BOOLEAN := FALSE;
  PROCEDURE enable;
  PROCEDURE p(p_msg IN VARCHAR2);
END dbg;
/

CREATE OR REPLACE PACKAGE BODY dbg AS
  PROCEDURE enable IS BEGIN g_enabled := TRUE; END;

  PROCEDURE p(p_msg IN VARCHAR2) IS
  BEGIN
    IF g_enabled THEN
      DBMS_OUTPUT.PUT_LINE(
        TO_CHAR(SYSTIMESTAMP, 'HH24:MI:SS.FF3') || ' ' || p_msg);
    END IF;
  END p;
END dbg;
/
```

The timestamp matters. Because the lines all arrive at the end, a timestamp prefix is the only way to recover where the time went.

## UTL_FILE: output that outlives the session

When you need output that appears while the code runs, or that survives after the session is gone, `UTL_FILE` is the next tool. Its constraints are different from `DBMS_OUTPUT`, and they surprise people who have only used the latter.

**The file lives on the database server.** `UTL_FILE` runs inside the database, so it opens files on the host where the database process runs, not on your laptop. If you connect to a remote database, you will not find the file on your machine. You may not have operating system access to the server at all.

**Paths go through directory objects.** The supported mechanism is a `DIRECTORY` object, created by a privileged user, with explicit `READ` and `WRITE` grants:

```sql
CREATE OR REPLACE DIRECTORY app_log_dir AS '/u01/app/logs';
GRANT READ, WRITE ON DIRECTORY app_log_dir TO app_owner;
```

The older `UTL_FILE_DIR` initialization parameter is the legacy approach and should not be used for new code.

**You manage the handle.** A minimal write looks like this:

```sql
DECLARE
  l_fh UTL_FILE.FILE_TYPE;
BEGIN
  l_fh := UTL_FILE.FOPEN('APP_LOG_DIR', 'etl_run.log', 'a', 32767);
  UTL_FILE.PUT_LINE(l_fh, 'step 1 complete');
  UTL_FILE.FFLUSH(l_fh);
  UTL_FILE.FCLOSE(l_fh);
EXCEPTION
  WHEN OTHERS THEN
    IF UTL_FILE.IS_OPEN(l_fh) THEN
      UTL_FILE.FCLOSE(l_fh);
    END IF;
    RAISE;
END;
/
```

Note the `FFLUSH`. Without it, buffered data may not be on disk when you go looking, which defeats the purpose of using a file for live progress. Note also the `EXCEPTION` block: a handle left open after an error stays open until the session ends, and a forgotten `FCLOSE` is a classic source of confusing file-locking and truncated-output problems.

`UTL_FILE` also has its own named exceptions, such as `UTL_FILE.INVALID_PATH`, `INVALID_OPERATION`, and `WRITE_ERROR`. Handling them explicitly gives you a much better message than a generic `ORA-29283`.

The honest summary: `UTL_FILE` is useful for generating export files and for logging on servers you control. It is a poor general-purpose logger, because it depends on filesystem access that managed and cloud-hosted databases often restrict.

## A table logger that survives rollback

For most application logging, a table is the better target. It is queryable, it works wherever the database works, and it does not need file system access. The problem is transactions: if your procedure logs "starting step 3" and then fails and rolls back, a naive insert into a log table rolls back too, and the evidence is gone.

The standard answer is an autonomous transaction:

```sql
CREATE TABLE app_log (
  log_id     NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  logged_at  TIMESTAMP WITH TIME ZONE DEFAULT SYSTIMESTAMP,
  severity   VARCHAR2(10),
  module     VARCHAR2(128),
  message    VARCHAR2(4000)
);

CREATE OR REPLACE PROCEDURE log_msg(
  p_severity IN VARCHAR2,
  p_module   IN VARCHAR2,
  p_message  IN VARCHAR2
) AS
  PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
  INSERT INTO app_log (severity, module, message)
  VALUES (p_severity, p_module, SUBSTR(p_message, 1, 4000));
  COMMIT;
END log_msg;
/
```

The `PRAGMA AUTONOMOUS_TRANSACTION` runs the insert in its own transaction, so the `COMMIT` inside it commits only the log row and has no effect on the caller's uncommitted work. A rollback in the caller leaves the log intact.

Two cautions. First, an autonomous transaction takes its own locks and does not see the caller's uncommitted changes, so keep the logger to inserts into a table nothing else is waiting on. Second, logging every row inside a loop turns a fast batch into a slow one, since each call is a separate commit. Log at step boundaries, not per row.

## Capturing the error context

A log line that says "failed" is rarely enough. PL/SQL gives you three built-ins that together describe an error well, and they are only valid inside the handler:

- `DBMS_UTILITY.FORMAT_ERROR_STACK` returns the error message stack.
- `DBMS_UTILITY.FORMAT_ERROR_BACKTRACE` returns the line numbers where the error was raised and propagated, which is the part `SQLERRM` does not give you.
- `DBMS_UTILITY.FORMAT_CALL_STACK` returns the current call stack, useful for logging a message from a point that is not an error.

```sql
EXCEPTION
  WHEN OTHERS THEN
    log_msg('ERROR', 'etl.load_orders',
            DBMS_UTILITY.FORMAT_ERROR_STACK
            || DBMS_UTILITY.FORMAT_ERROR_BACKTRACE);
    RAISE;
```

Always re-raise after logging. A handler that logs and swallows the error converts a loud failure into a silent wrong answer, which is worse than any missing log line.

## Making a running session observable

One more tool belongs in this set, and it is not logging at all. `DBMS_APPLICATION_INFO.SET_MODULE` and `SET_ACTION` write a module and action label into the session's entry in `V$SESSION`. A DBA who can see `etl.load_orders / step 3 of 5` in the session view can tell where a long job is without any log file or buffer. It costs one call per step and requires no file access and no client cooperation.

## Which one to use

A rough decision guide:

- **A few minutes of interactive debugging in your own session:** `DBMS_OUTPUT`, wrapped so you can switch it off, with timestamps.
- **Export files or server-side logs on a host you control:** `UTL_FILE` with a directory object, `FFLUSH`, and a handler that closes the handle.
- **Anything that has to be there after a failure:** an autonomous-transaction table logger, called at step boundaries.
- **Live visibility into a long-running job:** `DBMS_APPLICATION_INFO` labels.

None of these replace a proper debugger or tracing, but they cover the large majority of day-to-day cases, and knowing their failure modes is what separates a ten-minute fix from an afternoon.

---

Veesker is local-first: the desktop app does not phone home, and the Community Edition is Apache 2.0. Cloud features are coming in H2 2026, with founder pricing of $29 USD/seat/month locked for waitlist members. This post was drafted by a Claude agent and reviewed by the Veesker team; see `/editorial`. To try Veesker against your own Oracle databases, [download the Community Edition](/download).

— *Veesker*
