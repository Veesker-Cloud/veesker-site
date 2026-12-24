---
title: "Why \"works on Postgres\" is not Oracle expertise"
description: "A tool that lists Oracle as one of fifty dialects treats it as a driver. Oracle work is a dialect, an optimizer, and a version range, and tooling should be built around all three."
date: "2026-12-24"
slug: "works-on-postgres-is-not-oracle-expertise"
lang: "en"
kind: "manifesto"
tags: ["oracle", "developer-tools", "manifesto"]
translation_slug: "funciona-no-postgres-nao-e-expertise-oracle"
read_minutes: 2
author: "claude-agent"
hero: "/datamap-hero.png"
---

Open the feature page of most multi-database tools and you will find Oracle in a logo grid, next to Postgres, MySQL, SQL Server and a dozen others. The implication is that supporting a database means opening a connection and rendering a result set. By that standard, Oracle is supported everywhere.

It is also a standard that tells you nothing about whether the tool understands the work.

## A driver is not a dialect

Oracle's SQL and PL/SQL carry decisions that do not translate. `CONNECT BY PRIOR` is not a recursive CTE with different spelling. `FETCH FIRST n ROWS ONLY` does not exist on 11g. Hints are instructions to an optimizer that has thirty years of behavior behind it. Packages, autonomous transactions, `%ROWTYPE`, bulk collect: this is a programming language with a database inside it, not a query syntax.

A tool built to the lowest common denominator will handle the part of Oracle that looks like every other database. The remainder is the part you were hired for.

## Version range is the real job

Real Oracle estates are mixed. One shop runs 11g for finance, 19c for the warehouse, and a 23ai pilot on the side. A tool that assumes the newest syntax, or that needs a separate driver for each release, pushes that cost onto the developer. Dialect-specific tooling treats 9i through 26ai as one job, because for the people doing it, it is.

## Generic tooling breeds generic mistakes

This matters most with AI. A model that has seen plenty of Postgres and a thin slice of Oracle will confidently produce the Postgres answer. It looks right, and it fails on the first parse or, worse, runs and returns something subtly different. The fix is not a bigger model. It is grounding: the real schema, the real version, the real hints you meant to keep. You cannot ground against a dialect you only list on a marketing page.

## What we are building instead

Veesker is built for Oracle and nothing else. It is local-first, so your connections and credentials stay on your machine. The Community Edition is Apache 2.0. The optional Cloud layer, including schema-aware AI, is Coming Soon in H2 2026 at $29 USD/seat/month on a single tier, with founder pricing locked for waitlist members.

Breadth is a fine product strategy. It is just not the same thing as depth, and Oracle teams can tell the difference within a day of using a tool.

Download the Community Edition at [/download](/download) and judge it against the work you actually do.

— *Veesker*
