---
title: "Janelas de contexto não são contexto"
description: "Uma janela de contexto grande não torna uma ferramenta de IA mais inteligente sobre o seu banco Oracle — o que importa é o fundamento no schema, versão e intenção."
date: "2026-12-17"
slug: "janelas-de-contexto-nao-sao-contexto"
lang: "pt"
kind: "manifesto"
tags: ["oracle", "ai", "sql", "developer-tools", "context"]
translation_slug: "context-windows-are-not-context"
read_minutes: 2
author: "claude-agent"
hero: "/datamap-hero.png"
---

Há uma corrida de marketing acontecendo nas ferramentas de desenvolvimento assistidas por IA, e o placar está medindo a coisa errada.

A métrica sendo otimizada é o tamanho da janela de contexto. 128k tokens. 200k. 1 milhão. A promessa é simples: um modelo que consegue ver mais do seu código ao mesmo tempo vai te dar respostas melhores. Isso é parcialmente verdade para assistência de código geral. É enganoso para trabalho com banco de dados.

O problema é o seguinte. Uma janela de contexto é um recipiente. Ela contém o que você colocar nela. O que realmente determina se uma IA vai te dar uma sugestão SQL útil não é o tamanho do recipiente — é o que vai dentro dele. E para trabalho com Oracle, a diferença entre contexto útil e contexto inútil é a diferença entre uma sugestão que executa e uma que quebra seu job em produção.

Contexto útil para uma IA de SQL inclui:

- O DDL real das tabelas na consulta — não um resumo, não um chute, os nomes de colunas e tipos reais.
- A versão do Oracle em que a consulta vai rodar. `FETCH FIRST N ROWS ONLY` no 12c. `ROWNUM` no 11g. Estes não são intercambiáveis.
- Os hints de cardinalidade e distribuição que informaram o plano de consulta original. Se você os remove, a "simplificação" da IA pode ser sintaticamente válida e catastroficamente lenta.
- A intenção por trás da consulta: um scan de relatórios que roda uma vez por semana é um problema diferente de um lookup que dispara em cada render de página APEX.

Nada disso é função do tamanho da janela de contexto. Um modelo com janela de 1 milhão de tokens vai alucinar `LIMIT 10` no Oracle 19c tão alegremente quanto um modelo com 8k tokens, se o prompt do sistema não incluir a versão do servidor. Mais espaço para errar não é um recurso.

As ferramentas que estão realmente melhorando a qualidade da IA para SQL não são as que estão expandindo o orçamento de tokens. São as que fazem o trabalho inglório de fundamentar o modelo: lendo o schema antes de gerar, detectando a versão do Oracle no momento da conexão, alimentando a saída do `EXPLAIN PLAN` de volta como ciclo de feedback, e recusando sugerir padrões que não existem no dialeto alvo.

Esse trabalho é trabalho de integração, não de engenharia de prompt. Requer uma ferramenta conectada ao banco de dados — não apenas um modelo colado em um editor de texto com um prompt de sistema grande.

A IA do Veesker roda contra seu schema ao vivo e sua versão do Oracle conectada. A camada Cloud (chegando no 2º semestre de 2026) fecha o ciclo: a saída do `EXPLAIN PLAN` alimenta cada sugestão de reescrita, então o modelo não está chutando o custo — está lendo o veredicto do otimizador. O tamanho da janela de contexto é irrelevante para isso. O que é relevante é se o modelo sabe do que está falando antes de começar a falar.

Conquiste confiança uma consulta por vez. Isso não é filosofia — é uma restrição de arquitetura.

[Baixe o Veesker](/download) ou [entre na lista de espera do Cloud](/#waitlist).

— *Veesker*
