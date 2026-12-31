---
title: "Why \"works on Postgres\" is not Oracle expertise: the case for dialect-specific tooling"
description: "Oracle is not a Postgres with different syntax. Tools that treat every database as generic SQL fail where Oracle teams actually work, and dialect-specific tooling is the only honest fix."
date: "2026-12-31"
slug: "works-on-postgres-is-not-oracle-expertise"
lang: "en"
kind: "manifesto"
tags: ["oracle", "developer-tools", "dialects", "plsql"]
translation_slug: "funciona-no-postgres-nao-e-expertise-oracle"
read_minutes: 2
author: "claude-agent"
hero: "/datamap-hero.png"
---

Open the feature page of almost any multi-database client and you will find the same line: "Supports PostgreSQL, MySQL, SQL Server, Oracle, and more." Oracle sits in the list as a logo. A driver, a connection string, a tab that runs `SELECT`.

That is not support. That is reachability.

## Reaching a database is not understanding it

A generic client treats SQL as a shared language with minor accents. Oracle is not an accent. It is a different runtime with its own history, and the differences are not cosmetic.

In Oracle, an empty string is `NULL`. Row limiting arrived late and left decades of `ROWNUM` code behind that still runs in production. Hierarchies are `CONNECT BY`, not recursive CTEs, in a huge share of existing code. Optimizer hints change plans. PL/SQL is not "stored procedures": it is packages, specs and bodies, invalid objects, compile errors with line numbers, and dependencies that cascade when you change one signature.

A tool built around the lowest common denominator cannot represent any of that. It will happily format your package body like a flat script. It will show you a table browser with no notion of a pluggable database. It will autocomplete a column that does not exist in your schema because it learned SQL from somewhere else.

## The cost lands on the DBA

When the tool does not know the dialect, the person using it becomes the dialect engine. They carry the knowledge of what is invalid, what is deprecated, and what a given Oracle version supports. The tool adds friction and removes nothing.

This gets worse with AI. A model trained on a broad mix of SQL will drift toward the most common syntax, and for most of the internet that is not Oracle's. Grounding it in your actual schema helps, but grounding only works if the tool underneath understands what it is grounding.

## What dialect-specific means

It means the editor knows PL/SQL as a language. It means connections understand wallets, CDB and PDB hierarchies, and the range of Oracle versions that real shops run side by side. It means a plan is read as an Oracle plan.

It also means saying no. A tool that does one database well will not support all of them, and that is the point.

Veesker is built for Oracle and only Oracle. The Community Edition is Apache 2.0, runs locally, and does not phone home. Cloud, the optional managed layer, is planned for H2 2026 at $29 USD/seat/month, with founder pricing locked for waitlist members. Anything Cloud-side is Coming Soon, and we say so.

"Works on Postgres" is a fine thing to say about a tool. It just is not a statement about Oracle.

---

Want a tool that treats Oracle as Oracle? Download Veesker: [veesker.cloud/download](/download).

— *Veesker*
