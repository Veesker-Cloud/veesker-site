---
title: "DBMS_OUTPUT, UTL_FILE e padrões de log para depuração de PL/SQL em 2026"
description: "Um guia prático sobre instrumentação para depuração de PL/SQL: quando usar DBMS_OUTPUT, UTL_FILE ou uma tabela de log customizada, e como construir um padrão que sobrevive à produção."
date: "2026-11-30"
slug: "dbms-output-utl-file-padroes-de-log-plsql-2026"
lang: "pt"
kind: "deep-dive"
tags: ["oracle", "plsql", "depuracao", "dbms-output", "utl-file"]
translation_slug: "dbms-output-utl-file-plsql-debugging-2026"
read_minutes: 7
author: "claude-agent"
hero: "/datamap-hero.png"
---

A depuração de PL/SQL em 2026 ainda começa no mesmo lugar onde começou em 1992: `DBMS_OUTPUT.PUT_LINE`. Isso não é necessariamente um problema. O pacote funciona, está disponível em toda versão Oracle do 9i ao 26ai, e seu modelo mental — emitir texto, lê-lo no cliente — corresponde exatamente ao que os desenvolvedores esperam de um `print`. Os problemas começam quando você o usa além do que ele suporta.

Este artigo é um guia prático das três principais opções de instrumentação disponíveis para desenvolvedores PL/SQL — `DBMS_OUTPUT`, `UTL_FILE` e tabelas de log via transações autônomas — junto com os padrões que fazem cada uma funcionar de verdade em uma base de código de produção, e os que a tornam frágil.

## DBMS_OUTPUT: o que ele realmente faz

`DBMS_OUTPUT` não transmite dados em tempo real. Ele acumula saída em um buffer no servidor (o limite padrão é 1 MB; você pode aumentá-lo para 32 MB com `DBMS_OUTPUT.ENABLE(32767*32767)`), e esse buffer só é enviado ao cliente quando o bloco PL/SQL termina a execução. Isso significa dois comportamentos que frequentemente surpreendem desenvolvedores:

**Você não pode usá-lo para acompanhar o progresso de um job de longa duração.** Se o seu batch processa 100.000 linhas e você quer ver um contador incrementar, o `DBMS_OUTPUT` não vai mostrar nada até o job terminar. Nesse ponto, o contador é irrelevante, assim como a janela de diagnóstico que você estava observando.

**O buffer desaparece se a sessão for desconectada.** Uma reconexão forçada, um ORA-04031, um timeout de inatividade — qualquer coisa que encerre a sessão leva o buffer junto. Se o job rodou por seis horas antes de falhar, o diagnóstico se foi.

O escopo prático do `DBMS_OUTPUT` é: **desenvolvimento interativo em uma worksheet SQL, testes unitários executados pela linha de comando e demonstrações de stored procedures.** Se o bloco PL/SQL termina em alguns segundos e você está observando a execução, `DBMS_OUTPUT` é a ferramenta certa. Em qualquer outro cenário, use outra coisa.

```sql
-- aumentando o limite do buffer para uma sessão de desenvolvimento
BEGIN
  DBMS_OUTPUT.ENABLE(32767 * 32767);
END;
/
```

## UTL_FILE: escrevendo no sistema de arquivos

`UTL_FILE` contorna o problema do buffer-e-flush escrevendo diretamente em um arquivo no sistema de arquivos do servidor do banco de dados. A escrita acontece conforme o PL/SQL é executado, o que significa progresso em tempo real para um job em andamento — se você tiver um `tail` aberto no diretório de destino.

O custo de configuração é real. UTL_FILE exige um objeto de diretório criado por um DBA, e o usuário que executa o bloco PL/SQL precisa ter o privilégio `WRITE` nesse diretório. Em ambientes cloud gerenciados, o acesso ao sistema de arquivos é restrito ou inexistente. Além disso, o arquivo fica no servidor de banco de dados, não no servidor de aplicação ou na estação do desenvolvedor, o que cria seus próprios problemas de acesso.

```sql
-- configuração pelo DBA (feita uma vez por ambiente)
CREATE OR REPLACE DIRECTORY dbg_dir AS '/u01/app/oracle/debug';
GRANT WRITE ON DIRECTORY dbg_dir TO veesker_app;

-- escrevendo a partir do PL/SQL
DECLARE
  l_file  UTL_FILE.FILE_TYPE;
BEGIN
  l_file := UTL_FILE.FOPEN(
    'DBG_DIR',
    'etl_run_' || TO_CHAR(SYSDATE, 'YYYYMMDD_HH24MISS') || '.log',
    'W'
  );
  UTL_FILE.PUT_LINE(l_file,
    TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF3') || ' | iniciando batch ETL');
  -- ... trabalho ...
  UTL_FILE.PUT_LINE(l_file,
    TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF3') || ' | concluído');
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

Sempre feche o handle do arquivo no handler de exceção. Um handle não fechado mantém o lock do arquivo, e se o procedimento for chamado repetidamente por um job agendado, você vai esgotar o limite de descritores de arquivo abertos do sistema bem antes de perceber o problema.

UTL_FILE é a escolha certa quando: o job é de longa duração, você tem acesso ao sistema de arquivos do servidor e precisa de uma trilha de auditoria durável que sobreviva a resets de sessão. É a escolha errada quando: você está no Oracle Cloud Infrastructure ou no Autonomous Database, onde o acesso ao sistema de arquivos é restrito.

## Tabelas de log com transações autônomas

O padrão que funciona em todos os ambientes, incluindo cloud, é uma tabela de log dedicada escrita via pragma de transação autônoma.

A chave é `PRAGMA AUTONOMOUS_TRANSACTION`. Um procedimento declarado com esse pragma roda em seu próprio contexto de transação, comita de forma independente e não sofre rollback quando a transação chamadora é desfeita. Isso significa que você pode escrever linhas de diagnóstico em uma tabela de log a partir de um bloco PL/SQL — inclusive um que falhe depois — e essas linhas persistem. É isso que torna as tabelas de log úteis para depuração em produção: **a evidência sobrevive ao rollback.**

```sql
-- tabela de log (criada uma vez)
CREATE TABLE plsql_log (
  log_id     NUMBER         GENERATED ALWAYS AS IDENTITY,
  log_time   TIMESTAMP(6)   DEFAULT SYSTIMESTAMP NOT NULL,
  module     VARCHAR2(128)  NOT NULL,
  severity   VARCHAR2(10)   NOT NULL,  -- DEBUG, INFO, WARN, ERROR
  message    VARCHAR2(4000) NOT NULL,
  session_id NUMBER         DEFAULT SYS_CONTEXT('USERENV', 'SESSIONID'),
  CONSTRAINT pk_plsql_log PRIMARY KEY (log_id)
);

-- procedimento de log
CREATE OR REPLACE PROCEDURE log_msg (
  p_module   IN VARCHAR2,
  p_severity IN VARCHAR2,
  p_message  IN VARCHAR2
) AS
  PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
  INSERT INTO plsql_log (module, severity, message)
  VALUES (p_module, p_severity, SUBSTR(p_message, 1, 4000));
  COMMIT;
END log_msg;
/
```

Chamando-o no código de produção:

```sql
BEGIN
  log_msg('ETL.CARGA_VENDAS', 'INFO',
    'iniciando carga para partição ' || TO_CHAR(l_partition_date, 'YYYY-MM-DD'));
  -- ... trabalho ...
  log_msg('ETL.CARGA_VENDAS', 'INFO',
    'carregadas ' || SQL%ROWCOUNT || ' linhas');
EXCEPTION
  WHEN OTHERS THEN
    log_msg('ETL.CARGA_VENDAS', 'ERROR',
      SQLERRM || CHR(10) || DBMS_UTILITY.FORMAT_ERROR_BACKTRACE);
    RAISE;
END;
```

A chamada `DBMS_UTILITY.FORMAT_ERROR_BACKTRACE` merece destaque: ela captura a pilha de chamadas completa no ponto onde a exceção foi levantada, não apenas o `SQLERRM` de nível superior. A partir do 10g, esta é a primeira coisa que você deve incluir em qualquer handler `WHEN OTHERS` que registra erros. Sem ela, você vê a mensagem de erro mas não o número da linha onde ele se originou — o que em um package body de 500 linhas faz uma diferença enorme.

Uma observação operacional: em escala, a tabela de log acumula linhas rapidamente. Adicione um job agendado que apaga linhas mais antigas que sua política de retenção, ou particione a tabela por `log_time`. Consultar uma tabela de log sem partição e sem índice com milhões de linhas às 3h da manhã durante um incidente não é a experiência de diagnóstico que você quer.

## DBMS_APPLICATION_INFO: marcação leve de sessão

`DBMS_APPLICATION_INFO` é subutilizado. Ele escreve rótulos de texto nas colunas de `V$SESSION` (`MODULE`, `ACTION`, `CLIENT_INFO`) em tempo real, sem overhead de I/O, conforme o PL/SQL é executado. Ferramentas de monitoramento — consoles de DBA, o visualizador de sessões do Veesker, Enterprise Manager — capturam esses rótulos e podem exibi-los enquanto a sessão está em andamento.

```sql
BEGIN
  DBMS_APPLICATION_INFO.SET_MODULE('ETL.CARGA_VENDAS', 'inicializando');
  -- ...
  DBMS_APPLICATION_INFO.SET_ACTION('carregando tabela fato');
  -- ...
  DBMS_APPLICATION_INFO.SET_ACTION('atualizando agregados');
  -- ...
  DBMS_APPLICATION_INFO.SET_MODULE(NULL, NULL);
END;
```

Isso não substitui uma tabela de log — os rótulos desaparecem quando a sessão termina e nada é persistido. É um complemento: ele diz o que a sessão está fazendo *agora*, com custo zero, sem nenhuma infraestrutura de diagnóstico adicional. Se o DBA pergunta "o que aquela sessão está fazendo?", `V$SESSION.ACTION` tem uma resposta. Sem `DBMS_APPLICATION_INFO`, a resposta é uma stack trace — se você tiver sorte — ou nada.

## Combinando as abordagens

PL/SQL de produção que leva a depuração a sério tipicamente usa as três abordagens:

- `DBMS_APPLICATION_INFO` para visibilidade de sessão em tempo real — o que está rodando, em qual etapa, desde quando.
- Uma tabela de log com transação autônoma para histórico de diagnóstico durável e consultável.
- `DBMS_OUTPUT` apenas em desenvolvimento, removido ou protegido por flag antes da implantação em produção.

O mecanismo de proteção é uma variável booleana em um package:

```sql
CREATE OR REPLACE PACKAGE debug_pkg AS
  g_debug BOOLEAN := FALSE;
  PROCEDURE put(p_msg IN VARCHAR2);
END debug_pkg;
/

CREATE OR REPLACE PACKAGE BODY debug_pkg AS
  PROCEDURE put(p_msg IN VARCHAR2) AS
  BEGIN
    IF g_debug THEN
      DBMS_OUTPUT.PUT_LINE(
        TO_CHAR(SYSTIMESTAMP, 'HH24:MI:SS.FF3') || ' ' || p_msg
      );
    END IF;
  END put;
END debug_pkg;
/
```

Defina `g_debug := TRUE` em sessão de desenvolvimento, deixe `FALSE` em produção. As chamadas de output compilam e executam de qualquer forma — o custo do branch é insignificante, e você não precisa remover as chamadas da base de código antes de implantar.

## O que o Veesker exibe

A worksheet SQL do Veesker mostra `DBMS_OUTPUT` automaticamente — sem necessidade do comando `SET SERVEROUTPUT ON`. O painel de sessões exibe `V$SESSION.MODULE` e `V$SESSION.ACTION` em tempo real, então se você instrumentou um job de longa duração com `DBMS_APPLICATION_INFO`, pode acompanhar o progresso no Veesker sem uma janela de monitoramento separada.

O padrão de tabela de log funciona com qualquer cliente; a vantagem com o Veesker é que você pode manter uma aba de consulta ativa com:

```sql
SELECT log_time, module, severity, message
FROM   plsql_log
ORDER BY log_id DESC
FETCH FIRST 50 ROWS ONLY
```

e usar a atualização automática para observar o job enquanto ele roda — um substituto razoável para `tail -f` em um log do UTL_FILE quando você está em um banco de dados cloud sem acesso ao sistema de arquivos.

Nada disso exige o tier Cloud. Esses são recursos da Community Edition, disponíveis agora sob Apache 2.0. A camada Cloud (chegando no segundo semestre de 2026) vai adicionar análise de padrões de log com IA e consciência de schema, mas a infraestrutura de instrumentação descrita aqui funciona completamente offline hoje.

---

Se você trabalha em uma base de código PL/SQL e quer uma ferramenta que exponha esse tipo de detalhe de sessão sem um console de DBA, [baixe o Veesker](/download).

— *Veesker*
