---
tags: [dbsec, privilegios, impacto, ofensivo, pos-exploracao]
status: em-estudo
---

# Privilégios, Impacto e Pós-Exploração Controlada em Bancos

## Objetivo

Depois de validar uma falha, medir impacto real sem extrapolar escopo.

## Pergunta central

> O que a conta do banco usada pela aplicação pode fazer?

## Dimensões

- leitura;
- escrita;
- deleção;
- DDL;
- acesso a schemas;
- funções perigosas;
- acesso a arquivos;
- administração;
- auditoria;
- disponibilidade.

## Demonstração segura

Prefira:

- dados fictícios;
- conta de teste;
- registro próprio;
- tabela de teste;
- homologação;
- prova por metadata;
- evidência de grant.

Evite sem autorização explícita:

- dump real;
- alteração real;
- criação de usuário;
- desativação de logs;
- shell;
- persistência;
- movimentação lateral.

## Por SGBD

### PostgreSQL

Avalie:

- role;
- herança;
- superuser;
- schema grants;
- RLS;
- functions;
- permissões em `PUBLIC`.

### MySQL

Avalie:

- grants;
- usuário e host;
- privilégios globais;
- FILE;
- root remoto;
- roles.

### SQL Server

Avalie:

- `db_owner`;
- `sysadmin`;
- server roles;
- linked servers;
- SQL Agent.

### Oracle

Avalie:

- roles;
- system privileges;
- object privileges;
- packages;
- directory objects.

### MongoDB

Avalie:

- roles;
- databases;
- collections;
- cluster roles;
- access control.

## Matriz rápida

| Privilégio | Impacto provável |
|---|---|
| SELECT restrito | leitura limitada |
| SELECT amplo | vazamento |
| INSERT/UPDATE | integridade |
| DELETE | perda de dados |
| DDL | alteração estrutural |
| admin | comprometimento amplo |

## Escrita de impacto

Ruim:

```text
O atacante pode invadir o banco.
```

Melhor:

```text
A conta utilizada pela aplicação possui permissão de leitura sobre tabelas além das necessárias ao endpoint afetado. Assim, uma SQL Injection nesse fluxo pode ampliar o impacto de confidencialidade para dados fora do módulo testado.
```

## Relações

- [[30 - Matriz de Severidade para Vulnerabilidades em Bancos]]
- [[07 - Hardening por SGBD]]
