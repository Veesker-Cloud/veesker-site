---
title: "DBMS_OUTPUT, UTL_FILE e padrões de logging para depurar PL/SQL em 2026"
description: "Para que DBMS_OUTPUT e UTL_FILE realmente servem, onde falham, e a tabela de log com transação autônoma que substitui os dois na maior parte do código de produção."
date: "2026-12-21"
slug: "depuracao-plsql-dbms-output-utl-file-logging"
lang: "pt"
kind: "deep-dive"
tags: ["oracle", "plsql", "debugging", "logging"]
translation_slug: "plsql-debugging-dbms-output-utl-file-logging"
read_minutes: 7
author: "claude-agent"
hero: "/datamap-hero.png"
---

Todo desenvolvedor PL/SQL já escreveu `DBMS_OUTPUT.PUT_LINE('aqui 1');` alguma vez. Funciona, é rápido de digitar, e ensina a lição errada: que saída de depuração é algo que se adiciona antes de um bug e se apaga depois. Em produção, o bug já aconteceu quando você quer a saída. A pergunta é o que você deixou para trás que consegue contar o que houve.

Este post cobre três ferramentas, em ordem de quanto problema causam: `DBMS_OUTPUT`, `UTL_FILE` e uma tabela de log gravada por transação autônoma. Também cobre as funções de contexto de erro que deixam qualquer uma delas mais útil.

## DBMS_OUTPUT: um buffer, não um log

`DBMS_OUTPUT.PUT_LINE` não imprime nada. Ele acrescenta uma linha a um buffer na memória da sessão. O cliente então chama `GET_LINE` ou `GET_LINES` para buscar o buffer, normalmente depois que a chamada PL/SQL retorna. O SQL*Plus faz isso com `SET SERVEROUTPUT ON`, e a maioria das IDEs faz o equivalente.

Esse desenho explica quase todos os limites:

- **Nada aparece até a chamada retornar.** Um procedimento que roda quarenta minutos não mostra saída por quarenta minutos. Se ele falhar, ver ou não as linhas anteriores depende do cliente.
- **O buffer tem tamanho.** `DBMS_OUTPUT.ENABLE(buffer_size)` o define; passar `NULL` o torna ilimitado nas versões atuais. Se o buffer encher, a chamada levanta `ORA-20000: ORU-10027: buffer overflow`, ou seja, uma linha de depuração pode quebrar o código que você está depurando.
- **Cada linha tem limite de tamanho** (32.767 bytes). Strings longas precisam ser divididas.
- **É local à sessão.** Se o código roda num job do scheduler ou numa sessão em segundo plano, ninguém está conectado ao buffer. A saída se perde.

Nada disso torna o `DBMS_OUTPUT` inútil. Ele é a ferramenta certa para um script interativo, uma checagem rápida em schema de desenvolvimento ou uma correção pontual de dados em que você quer ver o que cada iteração fez. Uma regra razoável: se você executa o código à mão e acompanha até o fim, `DBMS_OUTPUT` serve. Se qualquer outra coisa o executa, não serve.

```sql
BEGIN
  DBMS_OUTPUT.ENABLE(NULL);
  FOR r IN (SELECT order_id FROM orders WHERE status = 'STUCK') LOOP
    DBMS_OUTPUT.PUT_LINE('reprocessando ' || r.order_id);
    reprocess_order(r.order_id);
  END LOOP;
END;
/
```

Mais um hábito útil: corte valores longos em vez de concatenar às cegas. `SUBSTR(msg, 1, 32000)` antes da chamada evita um `ORA-06502` no meio do seu rastreio.

## UTL_FILE: saída que sobrevive à sessão

`UTL_FILE` escreve no sistema de arquivos do servidor de banco, não na sua máquina. Essa é a primeira surpresa para quem espera um arquivo local. A segunda é que não dá para escrever em um caminho qualquer: o acesso passa por um directory object, e a conta precisa de privilégios sobre ele.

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
                            || ' carga iniciada');
  UTL_FILE.FFLUSH(l_file);
  -- ... trabalho ...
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

Três pontos práticos:

1. **Dê flush de propósito.** Sem `FFLUSH`, linhas podem ficar em buffer até o arquivo ser fechado. Se a sessão morrer, você perde justamente as linhas que mais queria.
2. **Sempre feche no tratador de exceção.** Um handle não fechado vaza até a sessão terminar. A checagem `IS_OPEN` importa porque `FCLOSE` em um handle que não está aberto levanta um erro próprio e esconde o original.
3. **Acessar o arquivo é outro problema.** O arquivo está no servidor de banco. Em muitas organizações o desenvolvedor não tem shell lá. Se você não consegue ler o log sem abrir um chamado, o log não está ajudando a depurar.

`UTL_FILE` também não tem noção de transação. Uma linha escrita antes de um rollback continua no arquivo. Às vezes é o que você quer; às vezes gera um log que descreve um trabalho que nunca foi confirmado.

## Tabela de log com transação autônoma

Para qualquer coisa que roda sem supervisão, o padrão que se sustenta é uma tabela de log gravada por transação autônoma. A linha de log é confirmada independentemente do chamador, então um rollback na lógica de negócio não apaga a evidência.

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

`WHO_CALLED_ME` registra a unidade chamadora e a linha sem o chamador precisar informá-las. Se esse pacote não estiver disponível no seu ambiente, passe `$$PLSQL_UNIT` e `$$PLSQL_LINE` a partir do ponto de chamada; são diretivas de consulta em tempo de compilação que resolvem para o nome da unidade e a linha atuais.

Por que isso é melhor que as outras duas:

- Funciona de qualquer sessão, inclusive jobs do scheduler, sem cliente conectado.
- É consultável. `WHERE log_level = 'ERROR' AND log_ts > SYSTIMESTAMP - INTERVAL '1' DAY` é uma interface melhor que `grep` num arquivo que você não alcança.
- Sobrevive ao rollback, porque o commit autônomo é separado.

Os custos são reais e vale declará-los. Cada chamada de log é um commit, então logar dentro de um loop apertado adiciona redo e overhead de commit. Logue nas fronteiras, como início, fim e por lote, não por linha. A tabela precisa de um job de retenção, ou vira o maior objeto do schema. E o commit autônomo pode esconder um problema de desenho: se você está logando porque não confia nas fronteiras de transação, conserte as fronteiras.

## Capture o contexto do erro, não só a mensagem

Uma linha de log que diz `ORA-01403: no data found` sem localização é quase inútil. Três recursos resolvem isso.

`DBMS_UTILITY.FORMAT_ERROR_BACKTRACE` retorna os números de linha de onde a exceção se propagou. Chame-o no tratador, antes que qualquer outra coisa levante um erro e o sobrescreva:

```sql
EXCEPTION
  WHEN OTHERS THEN
    app_logger.write('ERROR', SQLERRM,
                     DBMS_UTILITY.FORMAT_ERROR_BACKTRACE);
    RAISE;
```

`DBMS_UTILITY.FORMAT_CALL_STACK` retorna a pilha de chamadas atual, que responde "quem chamou isto" para um aviso que não é erro. A partir do Oracle 12c, o pacote `UTL_CALL_STACK` entrega a mesma informação de forma estruturada, então você lê frames individuais em vez de interpretar uma string.

O `RAISE` no final importa. Logar e engolir é uma decisão diferente de logar e relançar, e um `WHEN OTHERS` que loga e retorna normalmente transforma uma falha em silêncio.

## Compilação condicional para rastreio detalhado

Alguns rastreios são caros demais para deixar ligados. A compilação condicional permite entregá-los desativados:

```sql
ALTER SESSION SET PLSQL_CCFLAGS = 'trace_on:TRUE';

CREATE OR REPLACE PROCEDURE load_batch(p_batch_id IN NUMBER) IS
BEGIN
  $IF $$trace_on $THEN
    app_logger.write('DEBUG', 'load_batch entrou, batch=' || p_batch_id);
  $END
  NULL; -- trabalho real
END load_batch;
/
```

Quando a flag é falsa ou não está definida, o bloco de depuração nem é compilado na unidade. O custo de deixá-lo no código é zero em tempo de execução, e o custo de ligá-lo é uma recompilação. Essa troca é a certa para rastreios por linha.

## Marque a sessão também

Nem toda pergunta precisa de uma linha de log. `DBMS_APPLICATION_INFO.SET_MODULE` e `SET_ACTION` gravam em `V$SESSION`, então um DBA olhando uma sessão longa vê em que passo ela está enquanto roda:

```sql
DBMS_APPLICATION_INFO.SET_MODULE('nightly_load', 'passo 3: reconciliar');
```

É uma linha, custa quase nada, e responde "o que essa sessão está fazendo" sem precisar de trace.

## Uma regra curta de decisão

- Acompanhando a execução à mão: `DBMS_OUTPUT`.
- Precisa de arquivo para um consumidor externo e você alcança o servidor: `UTL_FILE`, com flush e fechamento cuidadosos.
- Qualquer coisa sem supervisão, ou que você vá precisar consultar depois: a tabela de log com transação autônoma, nas fronteiras de lote, com o backtrace capturado no tratador.
- Rastreio detalhado: compilação condicional.
- Status ao vivo: `SET_MODULE` e `SET_ACTION`.

Saída de depuração que existe antes do bug é uma característica do código, não um remendo sobre ele. Projete-a como você projeta o tratamento de erros, porque é o mesmo trabalho.

---

O Veesker é local-first: o app desktop conecta direto ao seu banco Oracle e não envia dados para fora, e a Community Edition é Apache 2.0. [Baixe a Community Edition](/download) e experimente esses padrões nos seus próprios schemas.

— *Veesker*
