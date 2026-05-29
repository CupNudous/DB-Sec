---
tags: [sqli, mysql, postgresql, mssql, oracle, sqlite, ofensivo]
status: em-estudo
---

# SQL Injection por SGBD

## Objetivo

Entender diferenças práticas entre bancos ao testar SQLi em escopo autorizado.

## Comparação rápida

| Tema | MySQL | PostgreSQL | SQL Server | Oracle | SQLite |
|---|---|---|---|---|---|
| Erro comum | SQL syntax | syntax error at or near | Incorrect syntax near | ORA-xxxxx | SQLite error |
| Schema interno | information_schema | pg_catalog | sys | data dictionary | sqlite_master |
| Concatenação | `CONCAT()` | `||` | `+`/`CONCAT()` | `||` | `||` |
| Paginação | LIMIT | LIMIT/OFFSET | OFFSET/FETCH | FETCH/ROWNUM | LIMIT |
| Contexto típico | PHP | Django/Rails/Node | .NET | Java enterprise | local/mobile/CTF |

## MySQL/MariaDB

Observar:

- `information_schema`;
- usuários com host `%`;
- grants globais;
- root remoto;
- versão;
- plugins;
- logs.

Impacto depende de:

- grants;
- FILE privilege;
- permissões de escrita;
- acesso a schemas.

## PostgreSQL

Observar:

- roles;
- schemas;
- `PUBLIC`;
- RLS;
- extensões;
- `pg_hba.conf`;
- `search_path`.

Impacto depende de:

- role da aplicação;
- permissões em schemas;
- RLS;
- funções;
- extensões.

## SQL Server

Observar:

- `dbo`;
- `sys`;
- `db_owner`;
- `sysadmin`;
- linked servers;
- SQL Agent;
- auditoria.

Impacto depende de:

- roles de banco;
- roles de servidor;
- autenticação;
- features habilitadas.

## Oracle

Observar:

- `ORA-xxxxx`;
- schemas;
- packages;
- roles;
- Unified Auditing;
- listener;
- Critical Patch Updates.

Impacto depende de:

- grants;
- packages executáveis;
- roles;
- contas padrão;
- patching.

## SQLite

Observar:

- arquivo local;
- permissões de filesystem;
- `sqlite_master`;
- uso em mobile/desktop/CTF.

Impacto depende de:

- acesso ao arquivo;
- API que expõe dados;
- permissões locais.

## Uso prático

1. Faça fingerprinting.
2. Escolha testes compatíveis.
3. Interprete erro.
4. Avalie privilégios.
5. Consulte hardening específico.
6. Documente impacto real.

## Relações

- [[18 - Fingerprinting de SGBD em Testes Autorizados]]
- [[07 - Hardening por SGBD]]
