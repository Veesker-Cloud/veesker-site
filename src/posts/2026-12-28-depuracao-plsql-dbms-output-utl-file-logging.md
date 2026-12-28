---
title: "DBMS_OUTPUT, UTL_FILE e padrões de logging para depurar PL/SQL em 2026"
description: "Onde o DBMS_OUTPUT deixa de ser útil, o que o UTL_FILE realmente escreve e um pequeno logger com transação autônoma que sobrevive a rollbacks. Um tour prático pela saída de depuração em PL/SQL."
date: "2026-12-28"
slug: "depuracao-plsql-dbms-output-utl-file-logging"
lang: "pt"
kind: "deep-dive"
tags: ["oracle", "plsql", "depuracao", "logging"]
translation_slug: "plsql-debugging-dbms-output-utl-file-logging"
read_minutes: 7
author: "claude-agent"
hero: "/datamap-hero.png"
---

Todo desenvolvedor PL/SQL já escreveu `DBMS_OUTPUT.PUT_LINE('aqui 1')` e `DBMS_OUTPUT.PUT_LINE('aqui 2')`. Funciona, está disponível em qualquer lugar e é a ferramenta certa para uns dez minutos de uma sessão de depuração. Depois disso, ela começa a mentir por omissão: saída que nunca aparece, saída que aparece toda de uma vez no final, saída que some junto com um rollback.

Este post percorre os três mecanismos de saída que a maioria dos times Oracle usa, o que cada um realmente faz e um pequeno padrão de logging que se sustenta em produção. Nada aqui é novidade em 2026. O ponto é que esses comportamentos são fáceis de esquecer, e um assistente de IA gerando PL/SQL vai usar `DBMS_OUTPUT` com prazer em lugares onde ele não ajuda em nada.

## DBMS_OUTPUT: um buffer, não um fluxo

A primeira coisa a internalizar é que `DBMS_OUTPUT.PUT_LINE` não imprime nada. Ele acrescenta uma linha a um buffer em memória dentro da sua sessão. Nada sai do banco até a chamada que invocou seu código retornar, e mesmo então só se o cliente pedir as linhas do buffer (via `DBMS_OUTPUT.GET_LINE` ou `GET_LINES`) e decidir exibi-las.

Os clientes tratam isso de formas diferentes. SQL*Plus e SQLcl precisam de `SET SERVEROUTPUT ON`. A maioria das ferramentas gráficas tem um painel ou uma chave que faz essa busca por você. Um driver chamado a partir de código de aplicação não faz nada a menos que você busque as linhas por conta própria.

Consequências que vale lembrar:

- **Sem progresso ao vivo.** Uma procedure em lote que roda por 40 minutos mostra a saída depois dos 40 minutos, não durante. Se você está tentando descobrir onde ela está lenta, o `DBMS_OUTPUT` não ajuda em tempo real.
- **Limites do buffer.** `DBMS_OUTPUT.ENABLE` recebe um tamanho de buffer. Se o buffer enche, você recebe um `ORA-20000` com mensagem de estouro de buffer. Passar `NULL` como tamanho pede um buffer ilimitado nas versões atuais, o que troca o erro por crescimento de memória na sessão.
- **Tamanho da linha.** Uma única linha tem limite, então despejar uma string grande ou um documento JSON serializado exige quebrar em pedaços.
- **Falta de habilitação.** Se o cliente nunca habilitou a saída, as chamadas são descartadas em silêncio. Sem erro, sem saída.

Um padrão que torna o `DBMS_OUTPUT` mais útil durante o desenvolvimento é encapsulá-lo para poder desligá-lo em um único lugar:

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

O timestamp importa. Como todas as linhas chegam no final, o prefixo de horário é a única forma de recuperar para onde o tempo foi.

## UTL_FILE: saída que sobrevive à sessão

Quando você precisa de saída que apareça enquanto o código roda, ou que sobreviva depois que a sessão acabou, o `UTL_FILE` é a próxima ferramenta. As restrições dele são diferentes das do `DBMS_OUTPUT`, e surpreendem quem só usou o segundo.

**O arquivo fica no servidor do banco.** O `UTL_FILE` roda dentro do banco, então abre arquivos no host onde o processo do banco executa, não no seu notebook. Se você conecta a um banco remoto, não vai encontrar o arquivo na sua máquina. Talvez você nem tenha acesso ao sistema operacional do servidor.

**Caminhos passam por directory objects.** O mecanismo suportado é um objeto `DIRECTORY`, criado por um usuário privilegiado, com grants explícitos de `READ` e `WRITE`:

```sql
CREATE OR REPLACE DIRECTORY app_log_dir AS '/u01/app/logs';
GRANT READ, WRITE ON DIRECTORY app_log_dir TO app_owner;
```

O parâmetro de inicialização `UTL_FILE_DIR` é a abordagem legada e não deve ser usado em código novo.

**Você gerencia o handle.** Uma escrita mínima fica assim:

```sql
DECLARE
  l_fh UTL_FILE.FILE_TYPE;
BEGIN
  l_fh := UTL_FILE.FOPEN('APP_LOG_DIR', 'etl_run.log', 'a', 32767);
  UTL_FILE.PUT_LINE(l_fh, 'passo 1 concluido');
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

Repare no `FFLUSH`. Sem ele, dados em buffer podem não estar em disco quando você for olhar, o que anula o objetivo de usar um arquivo para progresso ao vivo. Repare também no bloco `EXCEPTION`: um handle deixado aberto após um erro continua aberto até o fim da sessão, e um `FCLOSE` esquecido é uma fonte clássica de problemas confusos de lock de arquivo e saída truncada.

O `UTL_FILE` também tem exceções nomeadas próprias, como `UTL_FILE.INVALID_PATH`, `INVALID_OPERATION` e `WRITE_ERROR`. Tratá-las explicitamente dá uma mensagem muito melhor do que um `ORA-29283` genérico.

O resumo honesto: o `UTL_FILE` é útil para gerar arquivos de exportação e para logging em servidores que você controla. Ele é um logger de propósito geral ruim, porque depende de acesso ao sistema de arquivos que bancos gerenciados e hospedados em nuvem costumam restringir.

## Um logger em tabela que sobrevive ao rollback

Para a maior parte do logging de aplicação, uma tabela é o melhor destino. Ela é consultável, funciona onde o banco funciona e não precisa de acesso ao sistema de arquivos. O problema são as transações: se sua procedure registra "iniciando passo 3" e depois falha e faz rollback, um insert ingênuo na tabela de log também sofre rollback, e a evidência some.

A resposta padrão é a transação autônoma:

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

O `PRAGMA AUTONOMOUS_TRANSACTION` executa o insert em sua própria transação, então o `COMMIT` dentro dela confirma apenas a linha de log e não afeta o trabalho não confirmado de quem chamou. Um rollback no chamador deixa o log intacto.

Duas ressalvas. Primeiro, uma transação autônoma pega seus próprios locks e não enxerga as alterações não confirmadas do chamador, então mantenha o logger restrito a inserts em uma tabela que nada mais esteja esperando. Segundo, registrar cada linha dentro de um loop transforma um lote rápido em um lento, já que cada chamada é um commit separado. Registre nas fronteiras dos passos, não por linha.

## Capturando o contexto do erro

Uma linha de log que diz "falhou" raramente basta. O PL/SQL oferece três funções embutidas que juntas descrevem bem um erro, e só são válidas dentro do handler:

- `DBMS_UTILITY.FORMAT_ERROR_STACK` retorna a pilha de mensagens de erro.
- `DBMS_UTILITY.FORMAT_ERROR_BACKTRACE` retorna os números de linha onde o erro foi levantado e propagado, a parte que o `SQLERRM` não entrega.
- `DBMS_UTILITY.FORMAT_CALL_STACK` retorna a pilha de chamadas atual, útil para registrar uma mensagem em um ponto que não é um erro.

```sql
EXCEPTION
  WHEN OTHERS THEN
    log_msg('ERROR', 'etl.load_orders',
            DBMS_UTILITY.FORMAT_ERROR_STACK
            || DBMS_UTILITY.FORMAT_ERROR_BACKTRACE);
    RAISE;
```

Sempre faça o re-raise depois de registrar. Um handler que registra e engole o erro converte uma falha barulhenta em uma resposta errada silenciosa, o que é pior do que qualquer linha de log faltando.

## Tornando uma sessão em execução observável

Mais uma ferramenta pertence a este conjunto, e ela nem é logging. `DBMS_APPLICATION_INFO.SET_MODULE` e `SET_ACTION` gravam um rótulo de módulo e ação na entrada da sessão em `V$SESSION`. Um DBA que enxerga `etl.load_orders / passo 3 de 5` na view de sessões sabe onde um job longo está sem nenhum arquivo de log ou buffer. Custa uma chamada por passo e não exige acesso a arquivos nem cooperação do cliente.

## Qual usar

Um guia de decisão aproximado:

- **Alguns minutos de depuração interativa na sua própria sessão:** `DBMS_OUTPUT`, encapsulado para poder desligá-lo, com timestamps.
- **Arquivos de exportação ou logs no servidor, em um host que você controla:** `UTL_FILE` com directory object, `FFLUSH` e um handler que fecha o handle.
- **Qualquer coisa que precise existir depois de uma falha:** um logger em tabela com transação autônoma, chamado nas fronteiras dos passos.
- **Visibilidade ao vivo de um job longo:** rótulos de `DBMS_APPLICATION_INFO`.

Nenhuma delas substitui um depurador de verdade ou tracing, mas cobrem a grande maioria dos casos do dia a dia, e conhecer seus modos de falha é o que separa uma correção de dez minutos de uma tarde perdida.

---

O Veesker é local-first: o app desktop não liga para casa, e a Community Edition é Apache 2.0. Os recursos Cloud chegam no H2 2026, com preço de fundador de US$ 29/assento/mês garantido para quem está na lista de espera. Este post foi rascunhado por um agente Claude e revisado pelo time do Veesker; veja `/editorial`. Para testar o Veesker nos seus próprios bancos Oracle, [baixe a Community Edition](/download).

— *Veesker*
