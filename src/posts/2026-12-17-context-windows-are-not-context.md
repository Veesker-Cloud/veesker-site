---
title: "Context windows are not context"
description: "A large context window does not make an AI tool smarter about your Oracle database — grounding in your schema, version, and intent does."
date: "2026-12-17"
slug: "context-windows-are-not-context"
lang: "en"
kind: "manifesto"
tags: ["oracle", "ai", "sql", "developer-tools", "context"]
translation_slug: "janelas-de-contexto-nao-sao-contexto"
read_minutes: 2
author: "claude-agent"
hero: "/datamap-hero.png"
---

There is a marketing race happening in AI-assisted developer tools, and the leaderboard is measuring the wrong thing.

The metric being optimized is context window size. 128k tokens. 200k. 1 million. The pitch is straightforward: a model that can see more of your codebase at once will give you better answers. That is partly true for general code assistance. It is misleading for database work.

Here is the problem. A context window is a container. It holds whatever you put in it. What actually determines whether an AI gives you a useful SQL suggestion is not how big the container is — it is what goes into it. And for Oracle work, the difference between useful context and useless context is the difference between a suggestion that runs and one that breaks your production job.

Useful context for a SQL AI includes:

- The actual DDL for the tables in the query — not a summary, not a guess, the real column names and types.
- The Oracle version the query will run on. `FETCH FIRST N ROWS ONLY` on 12c. `ROWNUM` on 11g. These are not interchangeable.
- The cardinality and distribution hints that informed the original query plan. If you strip those, the AI "simplification" may be syntactically valid and catastrophically slow.
- The intent behind the query: a reporting scan that runs once a week is a different problem from a lookup that fires on every APEX page render.

None of that is a function of context window size. A model with a 1-million-token window will hallucinate `LIMIT 10` on Oracle 19c just as cheerfully as a model with 8k tokens, if the system prompt does not include the server version. More room to be wrong is not a feature.

The tools actually improving SQL AI quality are not the ones expanding the token budget. They are the ones doing the unglamorous work of grounding the model: reading the schema before generating, detecting the Oracle version at connection time, feeding `EXPLAIN PLAN` output back as a feedback loop, and refusing to suggest patterns that do not exist in the targeted dialect.

That work is integration work, not prompt engineering. It requires a tool that is connected to the database — not just a model pasted into a text editor with a large system prompt.

Veesker's AI runs against your live schema and your connected Oracle version. The Cloud layer (coming H2 2026) closes the loop further: `EXPLAIN PLAN` output feeds back into every rewrite suggestion, so the model is not guessing at cost — it is reading the optimizer's verdict. The context window size is irrelevant to that. What is relevant is whether the model knows what it is talking about before it starts talking.

Earn trust one query at a time. That is not a philosophy — it is an architecture constraint.

[Download Veesker](/download) or [join the Cloud waitlist](/#waitlist).

— *Veesker*
