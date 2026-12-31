---
title: "Por que \"funciona no Postgres\" não é expertise em Oracle: o argumento por ferramentas específicas de dialeto"
description: "Oracle não é um Postgres com sintaxe diferente. Ferramentas que tratam todo banco como SQL genérico falham onde times Oracle realmente trabalham; só ferramentas específicas de dialeto resolvem isso."
date: "2026-12-31"
slug: "funciona-no-postgres-nao-e-expertise-oracle"
lang: "pt"
kind: "manifesto"
tags: ["oracle", "ferramentas-para-desenvolvedores", "dialetos", "plsql"]
translation_slug: "works-on-postgres-is-not-oracle-expertise"
read_minutes: 2
author: "claude-agent"
hero: "/datamap-hero.png"
---

Abra a página de funcionalidades de quase qualquer cliente multi-banco e você vai encontrar a mesma linha: "Suporta PostgreSQL, MySQL, SQL Server, Oracle e mais." O Oracle aparece na lista como um logotipo. Um driver, uma string de conexão, uma aba que executa `SELECT`.

Isso não é suporte. É alcance.

## Alcançar um banco não é entendê-lo

Um cliente genérico trata o SQL como uma língua comum com sotaques leves. O Oracle não é um sotaque. É outro runtime, com história própria, e as diferenças não são cosméticas.

No Oracle, string vazia é `NULL`. A limitação de linhas chegou tarde e deixou décadas de código com `ROWNUM` que ainda roda em produção. Hierarquias são `CONNECT BY`, e não CTEs recursivas, em uma parcela enorme do código existente. Hints do otimizador mudam planos. PL/SQL não é "stored procedure": são packages, specs e bodies, objetos inválidos, erros de compilação com número de linha e dependências que se propagam em cascata quando você muda uma assinatura.

Uma ferramenta construída sobre o menor denominador comum não consegue representar nada disso. Ela vai formatar o body do seu package como um script plano. Vai mostrar um navegador de tabelas sem noção de banco plugável. Vai autocompletar uma coluna que não existe no seu schema porque aprendeu SQL em outro lugar.

## O custo cai no DBA

Quando a ferramenta não conhece o dialeto, quem a usa vira o motor do dialeto. A pessoa carrega o conhecimento do que é inválido, do que está obsoleto e do que cada versão do Oracle suporta. A ferramenta acrescenta atrito e não remove nada.

Com IA isso piora. Um modelo treinado numa mistura ampla de SQL tende a derivar para a sintaxe mais comum, e para a maior parte da internet essa não é a do Oracle. Ancorar o modelo no seu schema real ajuda, mas só funciona se a ferramenta por baixo entende aquilo em que está ancorando.

## O que significa ser específico de dialeto

Significa que o editor conhece PL/SQL como linguagem. Significa que as conexões entendem wallets, hierarquias CDB e PDB e a variedade de versões Oracle que empresas reais rodam lado a lado. Significa ler um plano de execução como um plano Oracle.

Significa também dizer não. Uma ferramenta que faz bem um banco não vai suportar todos, e é exatamente esse o ponto.

O Veesker é feito para Oracle, e só para Oracle. A Community Edition é Apache 2.0, roda localmente e não envia dados para fora. O Cloud, a camada gerenciada opcional, está previsto para o segundo semestre de 2026 a US$ 29 por assento por mês, com preço de fundador garantido para quem está na lista de espera. Tudo que é do lado Cloud é Coming Soon, e dizemos isso claramente.

"Funciona no Postgres" é uma boa frase para dizer de uma ferramenta. Só não é uma afirmação sobre Oracle.

---

Quer uma ferramenta que trate Oracle como Oracle? Baixe o Veesker: [veesker.cloud/download](/download).

— *Veesker*
