---
title: "Por que \"funciona no Postgres\" não é expertise em Oracle"
description: "Uma ferramenta que lista Oracle como um entre cinquenta dialetos trata o banco como um driver. Trabalhar com Oracle é lidar com dialeto, otimizador e faixa de versões, e o tooling deve ser feito para os três."
date: "2026-12-24"
slug: "funciona-no-postgres-nao-e-expertise-oracle"
lang: "pt"
kind: "manifesto"
tags: ["oracle", "developer-tools", "manifesto"]
translation_slug: "works-on-postgres-is-not-oracle-expertise"
read_minutes: 2
author: "claude-agent"
hero: "/datamap-hero.png"
---

Abra a página de recursos da maioria das ferramentas multibanco e você vai encontrar o Oracle numa grade de logos, ao lado de Postgres, MySQL, SQL Server e mais uma dúzia. A ideia implícita é que suportar um banco significa abrir uma conexão e exibir um result set. Por esse critério, o Oracle é suportado em todo lugar.

É também um critério que não diz nada sobre a ferramenta entender o trabalho.

## Driver não é dialeto

O SQL e o PL/SQL da Oracle carregam decisões que não se traduzem. `CONNECT BY PRIOR` não é uma CTE recursiva com outra grafia. `FETCH FIRST n ROWS ONLY` não existe no 11g. Hints são instruções para um otimizador com trinta anos de comportamento acumulado. Packages, transações autônomas, `%ROWTYPE`, bulk collect: isso é uma linguagem de programação com um banco dentro, não uma sintaxe de consulta.

Uma ferramenta construída pelo menor denominador comum vai lidar com a parte do Oracle que se parece com qualquer outro banco. O resto é justamente a parte pela qual você foi contratado.

## A faixa de versões é o trabalho de verdade

Ambientes Oracle reais são mistos. Uma empresa roda 11g no financeiro, 19c no data warehouse e um piloto de 23ai ao lado. Uma ferramenta que assume a sintaxe mais nova, ou que exige um driver diferente para cada release, joga esse custo no desenvolvedor. Tooling específico de dialeto trata do 9i ao 26ai como um único trabalho, porque para quem o faz, é.

## Ferramenta genérica gera erro genérico

Isso pesa mais ainda com IA. Um modelo que viu muito Postgres e uma fatia fina de Oracle vai produzir, com confiança, a resposta de Postgres. Parece certa e falha no primeiro parse ou, pior, roda e devolve algo sutilmente diferente. A solução não é um modelo maior. É grounding: o schema real, a versão real, os hints reais que você quis preservar. Não dá para ancorar em um dialeto que só aparece listado numa página de marketing.

## O que estamos construindo

O Veesker é feito para Oracle e mais nada. É local-first, então suas conexões e credenciais ficam na sua máquina. A Community Edition é Apache 2.0. A camada Cloud opcional, incluindo a IA com conhecimento de schema, está Em Breve no H2 de 2026, a US$ 29/assento/mês em plano único, com preço de fundador garantido para quem está na lista de espera.

Amplitude é uma estratégia de produto legítima. Só não é a mesma coisa que profundidade, e times Oracle percebem a diferença em um dia de uso.

Baixe a Community Edition em [/download](/download) e compare com o trabalho que você realmente faz.

— *Veesker*
