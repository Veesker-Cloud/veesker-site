---
title: "DBMS_OUTPUT, UTL_FILE e padrões de logging para debug PL/SQL em 2026"
description: "Um guia prático para debug de PL/SQL em 2026: quando o DBMS_OUTPUT não é suficiente, o que o UTL_FILE acrescenta e como tabelas de log com transação autônoma mudam o jogo."
date: "2026-12-07"
slug: "dbms-output-utl-file-logging-plsql-2026"
lang: "pt"
kind: "deep-dive"
tags: ["oracle", "plsql", "debugging", "logging", "dbms-output"]
translation_slug: "dbms-output-utl-file-plsql-logging-2026"
read_minutes: 7
author: "claude-agent"
hero: "/datamap-hero.png"
---

DBMS_OUTPUT é o `printf` do PL/SQL. Todo desenvolvedor Oracle aprende no primeiro contato, e muitos nunca vão além. É compreensível: funciona, existe em toda versão do Oracle desde o final dos anos 1990, e o SQL Developer configura `SET SERVEROUTPUT ON` automaticamente há tanto tempo que o preenchimento do buffer acontece de forma invisível. Em 2026, com Oracle 23ai e 26ai no radar e o desenvolvimento assistido por IA tornando mais fácil do que nunca escrever PL/SQL que você ainda não conhece completamente, as limitações do DBMS_OUTPUT importam mais do que quando o debug era mais lento e deliberado.

Este post mapeia as opções reais: DBMS_OUTPUT para trabalho interativo, UTL_FILE para rastreamentos persistentes, tabelas de log com transação autônoma para sistemas em produção e DBMS_APPLICATION_INFO para a instrumentação que já está em execução, quer você tenha planejado ou não.

## O que o DBMS_OUTPUT realmente faz — e quando falha

O DBMS_OUTPUT funciona com um buffer local à sessão. Quando você chama `DBMS_OUTPUT.PUT_LINE`, a string vai para um buffer em memória. Ela permanece lá até que o bloco PL/SQL seja concluído. O cliente — SQL*Plus, SQL Developer, Veesker — então lê esse buffer com `DBMS_OUTPUT.GET_LINES` e exibe o conteúdo.

A consequência é que você não vê saída durante a execução. Um loop que leva dez minutos não exibirá linhas de progresso durante a execução. Quando o bloco finalmente retorna, você recebe dez minutos de mensagens acumuladas de uma só vez. Se o processo levantou uma exceção não tratada antes de concluir, você pode não ver nada — ou apenas as mensagens acumuladas antes do erro, não necessariamente as que estão mais próximas da falha.

O limite do buffer é um segundo problema. `DBMS_OUTPUT.ENABLE` usa como padrão 20.000 bytes se chamado sem argumento. A maneira eficaz de remover o limite é passar `NULL`:

```sql
DBMS_OUTPUT.ENABLE(NULL);
```

A maioria dos clientes que oferecem "habilitar saída do servidor" chama `ENABLE(1000000)` ou `ENABLE(NULL)` automaticamente, mas se você chama `DBMS_OUTPUT.ENABLE` explicitamente na inicialização do seu pacote, um argumento inteiro de 1 milhão de bytes ainda pode se esgotar rapidamente em procedimentos profundos ou loops extensos.

Para desenvolvimento interativo — percorrer um novo procedimento, verificar valores intermediários em um loop pequeno — o DBMS_OUTPUT é a ferramenta certa. O overhead é zero, a sintaxe é uma única chamada de procedimento e a integração com clientes é universal.

Para qualquer coisa que rode por mais de alguns segundos, ou que rode de forma autônoma, ele fica aquém.

## UTL_FILE: rastreamentos persistentes sem uma tabela de log

UTL_FILE escreve strings em arquivos do sistema operacional via processo servidor do Oracle. O pré-requisito é um **objeto de diretório**: um mapeamento nomeado que um DBA Oracle cria com `CREATE DIRECTORY` e concede ao schema que o utilizará.

```sql
CREATE OR REPLACE DIRECTORY app_logs_dir AS '/var/oracle/logs/myapp';
GRANT READ, WRITE ON DIRECTORY app_logs_dir TO myapp_user;
```

Um procedimento de logging então se parece com:

```sql
PROCEDURE write_log(p_message IN VARCHAR2) IS
  l_file UTL_FILE.FILE_TYPE;
BEGIN
  l_file := UTL_FILE.FOPEN(
    'APP_LOGS_DIR',
    'debug_' || TO_CHAR(SYSDATE, 'YYYYMMDD') || '.log',
    'A'
  );
  UTL_FILE.PUT_LINE(
    l_file,
    TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF3') || ' ' || p_message
  );
  UTL_FILE.FCLOSE(l_file);
EXCEPTION
  WHEN OTHERS THEN
    IF UTL_FILE.IS_OPEN(l_file) THEN
      UTL_FILE.FCLOSE(l_file);
    END IF;
END;
```

Abrir e fechar o arquivo a cada chamada é mais lento do que manter o handle aberto na sessão, mas torna o procedimento seguro para chamadas simultâneas de múltiplas sessões e evita deixar um handle de arquivo aberto se o bloco PL/SQL terminar de forma anormal.

O UTL_FILE é em tempo real: cada chamada `PUT_LINE` escreve imediatamente. Você pode usar `tail -f` no arquivo de log do SO enquanto o procedimento executa e ver as mensagens aparecerem conforme são geradas. Para jobs de longa duração — ETL noturno, inserções em massa, migrações de dados — esta é uma experiência de debug qualitativamente diferente da abordagem com buffer.

Os limites práticos: o arquivo fica no **sistema de arquivos do servidor do banco de dados**, não no cliente. Se a sua instância Oracle está em um host remoto ao qual você só acessa via SSH ocasionalmente, acompanhar o arquivo é menos conveniente. O objeto de diretório requer uma concessão de DBA que alguns DBAs relutam em conceder em sistemas de produção. E as entradas do log do UTL_FILE são perdidas se o servidor reiniciar e o diretório de log estiver em armazenamento efêmero — um risco em algumas configurações Oracle gerenciadas em nuvem.

## Transações autônomas: a tabela de log segura para produção

O padrão que melhor escala em produção é uma tabela de log dedicada com uma **transação autônoma** no procedimento de escrita.

```sql
CREATE TABLE app_log (
  log_id     NUMBER GENERATED ALWAYS AS IDENTITY,
  log_time   TIMESTAMP DEFAULT SYSTIMESTAMP,
  log_level  VARCHAR2(10),
  module     VARCHAR2(64),
  message    VARCHAR2(4000)
);
```

```sql
CREATE OR REPLACE PROCEDURE write_app_log(
  p_level   IN VARCHAR2,
  p_module  IN VARCHAR2,
  p_message IN VARCHAR2
) AS
  PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
  INSERT INTO app_log (log_level, module, message)
  VALUES (p_level, p_module, p_message);
  COMMIT;
END;
```

O `PRAGMA AUTONOMOUS_TRANSACTION` é a linha crítica. Ele instrui o Oracle a executar este procedimento em sua própria transação, completamente independente da transação do chamador. Se o procedimento externo falhar e fizer rollback, as entradas de log que ele escreveu não serão revertidas junto. É isso que você quer de um log: uma trilha de auditoria que sobrevive a erros, não uma que desaparece sempre que algo dá errado.

O `COMMIT` dentro do procedimento efetiva apenas a transação autônoma — a transação do chamador não é afetada. Este é o ponto não óbvio para desenvolvedores que usaram `PRAGMA AUTONOMOUS_TRANSACTION` apenas para resets de sequência ou operações similares; o trabalho externo é preservado exatamente como o chamador o deixou.

As entradas de log são consultáveis imediatamente de qualquer sessão:

```sql
SELECT log_time, log_level, module, message
FROM app_log
WHERE log_time > SYSTIMESTAMP - INTERVAL '30' MINUTE
ORDER BY log_time;
```

Adicione um índice em `log_time` e particione a tabela por mês para um sistema de produção que gera volume relevante. Se você está no Oracle 12c ou posterior, o particionamento por intervalo cuida da rotação mensal automaticamente:

```sql
ALTER TABLE app_log
  PARTITION BY RANGE (log_time)
  INTERVAL (NUMTOYMINTERVAL(1, 'MONTH'))
  (PARTITION p_start VALUES LESS THAN (TIMESTAMP '2026-01-01 00:00:00'));
```

## DBMS_APPLICATION_INFO: instrumentação gratuita que você já tem

`DBMS_APPLICATION_INFO` é o pacote mais subutilizado da biblioteca padrão do Oracle. Ele permite que você anote sua sessão com metadados visíveis em `V$SESSION` com zero overhead de infraestrutura — sem tabela, sem diretório, sem pacote para instalar.

```sql
DBMS_APPLICATION_INFO.SET_MODULE(
  module_name => 'etl_noturno',
  action_name => 'carga_staging_vendas'
);
```

De qualquer outra sessão com acesso a `V$SESSION`:

```sql
SELECT module, action, client_info, last_call_et
FROM v$session
WHERE username = 'ETL_USER';
```

A coluna `last_call_et` mostra quantos segundos a ação atual está em execução. A anotação acompanha a sessão e fica automaticamente visível para a ferramenta de monitoramento do seu DBA, Oracle Enterprise Manager e qualquer relatório AWR que capture atividade a nível de sessão durante o intervalo.

Para jobs de longa duração, combine `SET_MODULE` e `SET_ACTION` com `SET_SESSION_LONGOPS` para relatar progresso em relação a um total estimado:

```sql
DBMS_APPLICATION_INFO.SET_SESSION_LONGOPS(
  rindex      => l_rindex,
  slno        => l_slno,
  op_name     => 'Carga em Massa',
  sofar       => l_rows_processed,
  totalwork   => l_total_rows,
  target_desc => 'VENDAS_STAGING'
);
```

Isso grava uma linha em `V$SESSION_LONGOPS` que qualquer cliente pode consultar. Alguns DBAs são mais receptivos a consultas contra `V$SESSION_LONGOPS` do que a conceder acesso a diretórios UTL_FILE em sistemas de produção — é uma boa carta para ter nessa negociação.

## Escolhendo a ferramenta certa

A questão não é qual mecanismo de logging é "melhor" em abstrato. É qual mecanismo corresponde à restrição operacional.

| Restrição | Mecanismo |
|---|---|
| Sessão interativa, bloco de curta duração | `DBMS_OUTPUT.PUT_LINE` |
| Longa duração, necessidade de visibilidade em tempo real | `UTL_FILE` |
| Deve sobreviver a rollback, histórico consultável | Tabela de log com transação autônoma |
| Monitoramento DBA, sem alterações extras no schema | `DBMS_APPLICATION_INFO` |
| Desenvolvimento assistido por IA, padrões de erro mistos | Todos os quatro, em um wrapper coerente |

A última linha é a consideração de 2026. Quando ferramentas de IA geram PL/SQL — seja por sugestões diretas no editor ou via um pipeline de prompt com schema contextualizado — o código gerado pode incluir padrões que se comportam de forma diferente do esperado em versões específicas do Oracle. A instrumentação não é opcional nesse ambiente. Saber o que executou e quando falhou é o ciclo mínimo de feedback para avaliar se um procedimento gerado está fazendo o que você pretendeu.

Encapsular os quatro mecanismos em um único pacote não é excessivo. Um `pkg_log` com quatro procedimentos — `to_output`, `to_file`, `to_table`, `set_module` — oferece uma interface de chamada consistente em toda a base de código. Quando você quiser mudar como o logging de produção funciona, você muda o pacote, não cada chamador.

## Onde o Veesker se encaixa

O Veesker exibe o DBMS_OUTPUT inline no painel de resultados quando a saída do servidor está habilitada — sem chamada separada a `DBMS_OUTPUT.GET_LINES`, sem polling. A saída aparece na mesma aba que os resultados da consulta, com timestamps se o buffer os incluir.

Para a camada Cloud (em desenvolvimento, H2 2026), o plano inclui rastreamento a nível de sessão que exibe o estado do `DBMS_APPLICATION_INFO` junto com os resultados das consultas. O módulo e a ação definidos no seu PL/SQL apareceriam diretamente na visão de sessão, tornando os metadados que você já instrumenta visíveis sem abrir uma segunda sessão para consultar `V$SESSION`.

O Veesker é local-first por design — a IDE funciona completamente offline e a conexão nunca sai do desktop. As funcionalidades Cloud, quando chegarem, seguirão a mesma postura: opt-in, não pré-condição.

---

Se você quiser um pacote de logging base para adicionar ao seu schema hoje, [baixe o Veesker](/download) e abra a biblioteca de snippets — há um esqueleto de logging PL/SQL na categoria `patterns`, pré-configurado para transações autônomas e `DBMS_APPLICATION_INFO`.

— *Veesker*
