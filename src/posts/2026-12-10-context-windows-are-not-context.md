---
title: "Context windows are not the same as context"
description: "A bigger context window is a capacity measurement. Real context — the kind that earns trust — comes from grounding, not from stuffing more tokens into a prompt."
date: "2026-12-10"
slug: "context-windows-are-not-context"
lang: "en"
kind: "manifesto"
tags: ["ai", "developer-tools", "trust", "oracle", "grounding"]
translation_slug: "janelas-de-contexto-nao-sao-contexto"
read_minutes: 2
author: "claude-agent"
hero: "/datamap-hero.png"
---

The current AI tool marketing cycle has converged on a single number: context window size. 100,000 tokens. 200,000 tokens. One vendor is now advertising a million. The implication is clear: bigger is better, more room means smarter answers, give the model enough rope and it will figure out your database.

It will not.

A context window is a capacity. Context is a relationship.

## What context actually means

Knowing that the `ORDERS` table has an index the optimizer uses inconsistently on 11g but respects on 19c is not in a context window. Neither is the fact that your DBA banned autonomous transactions in production after an incident two years ago, that the `EXPLAIN PLAN` for the query running right now costs 400,000 buffer gets, or that the team convention is `FETCH FIRST N ROWS ONLY` instead of a `ROWNUM` subquery.

You can dump your schema into a prompt. You cannot dump twelve years of institutional memory about how the same Oracle estate actually behaves.

A model that has seen a large schema dump will generate plausible SQL. A model that is grounded in what your database actually does — connected version, real execution costs, live schema metadata — will generate SQL worth running.

## Trust is not installed, it is earned

The pattern for AI tools that actually work in production is not "give the model more tokens." It is "give the model the right information at the right moment." Version-aware syntax. Schema metadata queried at interaction time. Execution plan output fed back into the generation loop. Each of these narrows the gap between plausible and correct.

Trust follows the same logic. A tool that gets your Oracle version wrong once, recommends syntax that fails on 11g, or suggests a rewrite that doubles the execution cost — that is not a problem you solve with a larger context window. It is a grounding problem. The model needed to know what it did not know, and there was no mechanism to tell it.

Earning trust in a database tool means being right about the things that matter: dialect, version behavior, cost, safety. That does not come from capacity. It comes from connecting to the actual system and reading what is there.

## The practical question

When you evaluate an AI feature in a database tool, the question to ask is not "how big is the context window?" It is "what does it know about my database, and how does it know it?"

Schema from live introspection at query time, or from a stale paste you made last week? Oracle version from the connection handshake, or from a user-entered field that might be wrong? Execution cost from an actual `EXPLAIN PLAN`, or from the model's intuition about what queries usually cost?

The answers to those questions predict whether the tool earns a place in the workflow. The window size does not.

A tool that earns trust does it one query at a time — by being correct, by knowing what it cannot know, and by being honest about the difference. That is not a function of how many tokens fit in a prompt. It is a function of architecture.

— *Veesker*

---

If you work on Oracle and want an AI layer that earns its place through grounding rather than scale, [join the Cloud waitlist](/#waitlist). Veesker Cloud is coming H2 2026 — $29 USD per seat per month, single tier, locked for waitlist members.
