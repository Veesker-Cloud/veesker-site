---
title: "DBMS_OUTPUT, UTL_FILE e padrões de logging para debug em PL/SQL em 2026"
description: "Um guia prático sobre saída e logging em PL/SQL: limitações do DBMS_OUTPUT, logging em arquivo com UTL_FILE, abordagens baseadas em tabela e como construir um pacote de logging leve para toda a equipe."
date: "2026-12-14"
slug: "dbms-output-utl-file-logging-em-plsql"
lang: "pt"
kind: "deep-dive"
tags: ["oracle", "plsql", "debugging", "logging", "ferramentas-dev"]
translation_slug: "dbms-output-utl-file-logging-plsql"
read_minutes: 6
author: "claude-agent"
hero: "/datamap-hero.png"
---

PL/SQL não tem breakpoints no sentido tradicional. É possível conectar um depurador a uma procedure com `DBMS_DEBUG` ou o protocolo mais recente `DBMS_DEBUG_JDWP`, mas a maioria das equipes Oracle não faz isso — a configuração é frágil, exige suporte específico da IDE e costuma quebrar quando um job roda no Scheduler ou dentro de uma trigger. A alternativa prática — a mesma que faz o PL/SQL funcionar desde o Oracle 7 — é instrumentação. Escreva saída. Escreva em um arquivo. Escreva em uma tabela. Saiba o que seu código estava fazendo quando falhou.

Este post trata dessas três abordagens em 2026: quando cada uma se encaixa, quais são suas limitações reais e como construir um pequeno pacote de logging que envolva as três por trás de uma interface única.

## DBMS_OUTPUT: a primeira ferramenta, não a única

`DBMS_OUTPUT.PUT_LINE` é o primeiro recurso que a maioria dos desenvolvedores PL/SQL busca. É simples, síncrono e não exige configuração além de `SET SERVEROUTPUT ON` na sessão. A saída aparece depois que o bloco PL/SQL termina de executar, coletada em um buffer em memória que o cliente lê quando a execução retorna.

A palavra-chave aqui é *depois*. `DBMS_OUTPUT` não é streaming. Se sua procedure roda por três minutos e lança uma exceção não tratada, você recebe o conteúdo do buffer até o ponto anterior à propagação da exceção — mas vê tudo de uma vez, somente após o término da execução. Não há rastreamento linha a linha que você possa acompanhar em tempo real.

O buffer tem limite de tamanho. O padrão era historicamente 20.000 bytes em versões mais antigas; a partir do Oracle 10g é possível chamar `DBMS_OUTPUT.ENABLE(NULL)` para remover o limite efetivamente (ou passar um tamanho explícito em bytes, até 1.048.576). Se você não chamar `ENABLE` explicitamente, IDEs e drivers costumam chamá-lo por você, mas o comportamento não é consistente entre clientes. Conhecer o comportamento da sua IDE aqui importa.

```sql
-- Inicialização explícita remove a ambiguidade
BEGIN
  DBMS_OUTPUT.ENABLE(NULL);
  -- ... lógica da procedure
  DBMS_OUTPUT.PUT_LINE('processando registro id=' || TO_CHAR(v_id));
END;
/
```

Outro limite importante: `DBMS_OUTPUT` não convive bem com fronteiras de transação autônoma. Se seu pacote de logging chamar `DBMS_OUTPUT.PUT_LINE` dentro de uma procedure com `AUTONOMOUS_TRANSACTION`, a saída é capturada no buffer daquela sub-sessão. Se o cliente chamador vai vê-la depende da implementação do driver. Na prática, `DBMS_OUTPUT` e transações autônomas não se misturam bem.

Use `DBMS_OUTPUT` para: depuração interativa em uma sessão que você controla, blocos anônimos de curta duração, inspeção rápida de iterações de loop. Não use como camada de instrumentação principal de um pacote em produção ou de um job agendado.

## UTL_FILE: quando você precisa de um trace persistente

`UTL_FILE` grava em arquivos no sistema de arquivos do servidor Oracle. O acesso é controlado por objetos de diretório: um DBA precisa criar um `DIRECTORY` e conceder `READ` ou `WRITE` sobre ele ao schema que executa o código.

```sql
-- Configuração pelo DBA (uma vez por ambiente)
CREATE OR REPLACE DIRECTORY app_log_dir AS '/opt/oracle/logs/app';
GRANT WRITE ON DIRECTORY app_log_dir TO app_schema;

-- Na procedure
DECLARE
  v_fh  UTL_FILE.FILE_TYPE;
BEGIN
  v_fh := UTL_FILE.FOPEN(
            'APP_LOG_DIR',
            'job_noturno_' || TO_CHAR(SYSDATE,'YYYYMMDD') || '.log',
            'A',
            32767);
  UTL_FILE.PUT_LINE(v_fh,
    TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF3') || ' [INFO] batch iniciado');
  -- ... lógica do job ...
  UTL_FILE.FCLOSE(v_fh);
EXCEPTION
  WHEN OTHERS THEN
    IF UTL_FILE.IS_OPEN(v_fh) THEN UTL_FILE.FCLOSE(v_fh); END IF;
    RAISE;
END;
```

O tamanho do buffer para uma única chamada de `PUT_LINE` é controlado pelo parâmetro `max_linesize` de `FOPEN`; o máximo é 32.767 bytes. Gravações em arquivo sobrevivem a falhas de sessão: se a procedure terminar de forma anormal, o que foi descarregado no arquivo está lá para inspeção.

As complicações práticas são operacionais. Os arquivos de log ficam no sistema de arquivos do servidor do banco, ao qual um desenvolvedor normalmente não tem acesso direto. Ler os logs exige SSH no servidor, uma exportação pelo DBA ou outro procedimento PL/SQL para lê-los de volta via `UTL_FILE.GET_LINE`. Em ambientes containerizados ou RAC, o arquivo aparece no nó que executou o job — pode ser necessário procurar em vários lugares depois do fato.

`UTL_FILE` é adequado para jobs em lote de longa duração, procedures ETL e qualquer coisa que precise de um trace durável que sobreviva a uma desconexão do cliente. Não é adequado como camada de logging principal para código OLTP.

## Logging em tabela: o meio-termo flexível

Fazer log em uma tabela com uma procedure de `AUTONOMOUS_TRANSACTION` oferece saída consultável e durável que não depende do estado da sessão do cliente nem do acesso ao sistema de arquivos do servidor. A configuração é uma pequena adição ao schema:

```sql
CREATE TABLE app_log (
  id          NUMBER GENERATED ALWAYS AS IDENTITY,
  logged_at   TIMESTAMP DEFAULT SYSTIMESTAMP NOT NULL,
  severity    VARCHAR2(10)  NOT NULL,
  module      VARCHAR2(64),
  message     VARCHAR2(4000),
  session_id  NUMBER DEFAULT SYS_CONTEXT('USERENV','SESSIONID')
);
```

A procedure de logging usa `PRAGMA AUTONOMOUS_TRANSACTION` para que ela confirme a linha de log sem afetar a transação no código chamador. Isso é essencial: um rollback na procedure principal não deve desfazer suas entradas de log.

```sql
CREATE OR REPLACE PROCEDURE log_msg(
  p_severity  VARCHAR2,
  p_module    VARCHAR2,
  p_message   VARCHAR2
) AS
  PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
  INSERT INTO app_log (severity, module, message)
  VALUES (UPPER(p_severity), p_module, SUBSTR(p_message, 1, 4000));
  COMMIT;
END log_msg;
/
```

Chamá-la é uma única linha: `log_msg('INFO', 'job_noturno', 'contagem de linhas=' || v_count)`.

A abordagem de tabela permite consultar logs por sessão, por janela de tempo, por severidade ou por nome de módulo — diretamente pelo SQL. Também permite que uma IDE moderna exiba a saída de log enquanto o job roda: em vez de aguardar o término da execução, você pode consultar `app_log` em um segundo painel e acompanhar as linhas aparecerem.

O único custo a gerenciar: cada chamada de `log_msg` é uma transação autônoma separada com commit. Para código OLTP de alto throughput que chama o logger centenas de vezes por segundo, esse custo se acumula. Nesse caso, bufferize as mensagens em uma coleção no nível do pacote e descarregue em um limiar ou no encerramento da procedure — mas essa otimização pertence ao corpo do pacote, não a cada chamador.

## Construindo um pacote que envolve os três

Bases de código em produção geralmente precisam exatamente de uma decisão: para onde vão as mensagens de log, e isso pode mudar sem mexer em cada procedure que o chama? Um pacote de invólucro fino torna o roteamento uma decisão de configuração em vez de uma reescrita.

```sql
CREATE OR REPLACE PACKAGE app_logger AS
  g_min_severity  PLS_INTEGER := 2; -- 1=DEBUG 2=INFO 3=WARN 4=ERROR

  PROCEDURE debug(p_module VARCHAR2, p_message VARCHAR2);
  PROCEDURE info (p_module VARCHAR2, p_message VARCHAR2);
  PROCEDURE warn (p_module VARCHAR2, p_message VARCHAR2);
  PROCEDURE error(p_module VARCHAR2, p_message VARCHAR2);
END app_logger;
/

CREATE OR REPLACE PACKAGE BODY app_logger AS

  PROCEDURE write_log(
    p_level    PLS_INTEGER,
    p_severity VARCHAR2,
    p_module   VARCHAR2,
    p_message  VARCHAR2
  ) AS
  BEGIN
    IF p_level < g_min_severity THEN RETURN; END IF;
    log_msg(p_severity, p_module, p_message);
    DBMS_OUTPUT.PUT_LINE(p_severity || ' [' || p_module || '] ' || p_message);
  END write_log;

  PROCEDURE debug(p_module VARCHAR2, p_message VARCHAR2) AS
  BEGIN write_log(1, 'DEBUG', p_module, p_message); END;

  PROCEDURE info(p_module VARCHAR2, p_message VARCHAR2) AS
  BEGIN write_log(2, 'INFO', p_module, p_message); END;

  PROCEDURE warn(p_module VARCHAR2, p_message VARCHAR2) AS
  BEGIN write_log(3, 'WARN', p_module, p_message); END;

  PROCEDURE error(p_module VARCHAR2, p_message VARCHAR2) AS
  BEGIN write_log(4, 'ERROR', p_module, p_message); END;

END app_logger;
/
```

O global do pacote `g_min_severity` permite alterar a verbosidade em tempo de execução com `EXECUTE app_logger.g_min_severity := 1` sem recompilar. Para cenários com múltiplas sessões — um job no Scheduler onde o estado do pacote é reiniciado entre invocações — você pode mover o limiar de severidade para uma tabela de configuração, ainda sem recompilação. A especificação do pacote permanece estável; o roteamento no corpo é a única coisa que muda quando o ambiente-alvo vai de desenvolvimento (tabela + DBMS_OUTPUT, limiar DEBUG) para produção (somente tabela, limiar ERROR).

## O que DBMS_APPLICATION_INFO acrescenta

Uma peça de instrumentação Oracle integrada que vale mencionar junto a esses padrões: `DBMS_APPLICATION_INFO`. Ela permite definir um nome de módulo e uma string de ação que aparecem em `V$SESSION`, `V$SQL` e snapshots do AWR sem nenhuma tabela de log ou arquivo.

```sql
BEGIN
  DBMS_APPLICATION_INFO.SET_MODULE(
    module_name => 'JOB_NOTURNO',
    action_name => 'carregar_resumo_vendas'
  );
  -- ... trabalho ...
  DBMS_APPLICATION_INFO.SET_ACTION('arquivar_linhas_processadas');
  -- ... mais trabalho ...
END;
```

Isso não substitui um pacote de logging — não há mensagem, timestamp ou histórico. O que oferece é visibilidade em tempo real nas consultas de monitoramento do DBA e em relatórios AWR: o DBA pode ver que o job noturno está atualmente em `arquivar_linhas_processadas` sem você escrever uma única linha em uma tabela de log. Vale adicionar a qualquer procedure de longa duração que um DBA precise monitorar.

## O que muda com uma IDE Oracle moderna

O padrão acima não é novo — seu núcleo remonta ao Oracle 8i e tem estado em pacotes de produção desde então. O que muda em 2026 é a ferramental ao redor dele.

O painel de execução da Veesker transmite o conteúdo do buffer `DBMS_OUTPUT` enquanto uma sessão roda. Ele também consulta uma tabela de log configurada pelo usuário e exibe novas linhas em um painel fixado, para que você possa acompanhar o `app_log` sendo preenchido quase em tempo real junto à saída de execução. Para jobs de longa duração iniciados na IDE, não é necessário acompanhar um arquivo no servidor nem aguardar o job terminar para ver o rastreamento.

A Veesker funciona completamente offline por padrão — a IDE não faz chamadas externas, e suas credenciais ficam no chaveiro do sistema operacional. A consulta à tabela de log ocorre dentro da sua sessão, contra seu banco de dados, sem que nenhum dado deixe a máquina local.

Para equipes que adotarem o Veesker Cloud (H2 2026), o logging ciente de schema está no roadmap: a camada de IA gerenciada reconhecerá chamadas a pacotes de logging comuns por assinatura, entenderá qual nível e módulo a chamada tem como alvo e exibirá entradas de log inline ao anotar código. Isso é diferente de um LLM genérico buscando padrões de "instrução de impressão" — requer conhecer seu schema, saber qual procedure é seu logger e rastrear quais módulos escrevem em quais tabelas. O aterramento importa aqui tanto quanto para reescritas de consultas.

---

Baixe a Veesker e conecte-se ao seu ambiente Oracle com streaming de DBMS_OUTPUT em tempo real e um painel de log fixado integrados: [veesker.cloud/download](/download).

— *Veesker*
