---
tags: [fingerprinting, sqli, dbsec, ofensivo]
status: em-estudo
---

# Fingerprinting de SGBD em Testes Autorizados

## Objetivo

Identificar o banco provável para escolher testes compatíveis e interpretar evidências.

## Fontes

- erro SQL;
- stack trace;
- nome do driver;
- ORM;
- comportamento de sintaxe;
- paginação;
- tabelas internas;
- logs;
- código;
- dependências;
- banners em serviços autorizados.

## Sinais comuns

| SGBD | Sinais |
|---|---|
| MySQL/MariaDB | `You have an error in your SQL syntax`, `information_schema`, backticks, `mysql2`, `mysqli` |
| PostgreSQL | `syntax error at or near`, `pg_catalog`, `::type`, `psycopg`, `Npgsql` |
| SQL Server | `Incorrect syntax near`, `dbo`, `sys`, `SqlClient`, ODBC Driver |
| Oracle | `ORA-xxxxx`, `DUAL`, packages, `ODP.NET`, JDBC Oracle |
| SQLite | `SQLite error`, `sqlite_master`, arquivos `.db` |
| MongoDB | `MongoServerError`, `BSON`, `ObjectId`, `Mongoose`, `CastError` |

## Ordem de confiança

1. código/configuração;
2. logs internos;
3. stack trace com driver;
4. erro nativo;
5. comportamento sintático;
6. inferência por framework.

## Falsos sinais

Cuidado com:

- WAF;
- proxy;
- ORM mascarando erro;
- página de erro genérica;
- microsserviço intermediário;
- cache.

## Registro

```markdown
# Fingerprinting

## Evidências
| Evidência | Fonte | Banco sugerido | Confiança |
|---|---|---|---|

## Banco provável
-

## Incertezas
-

## Próximo teste seguro
-
```

## Relações

- [[20 - SQL Injection por SGBD]]
- [[07 - Hardening por SGBD]]
