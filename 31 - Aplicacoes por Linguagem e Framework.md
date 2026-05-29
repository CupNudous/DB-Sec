---
tags: [frameworks, sqli, orm, ofensivo]
status: em-estudo
---

# Aplicações por Linguagem e Framework

## Objetivo

Reconhecer padrões de SQLi/ORM Injection por stack tecnológica.

## PHP

Pontos de atenção:

- `mysqli_query` com concatenação;
- PDO sem bind;
- WordPress plugins;
- Laravel raw queries;
- filtros e ordenação em Eloquent.

Sinais:

- erros de PDO;
- stack trace PHP;
- parâmetros GET clássicos.

## Python

Pontos de atenção:

- `sqlite3` com f-string;
- psycopg com concatenação;
- SQLAlchemy `text()` inseguro;
- Django `.raw()`;
- Flask/FastAPI com query manual.

Sinais:

- stack trace Python;
- erros psycopg;
- SQLite em apps pequenos.

## Node.js

Pontos de atenção:

- `mysql2`, `pg`, `knex`, Prisma, Sequelize, TypeORM;
- template string em SQL;
- filtros JSON;
- Mongoose;
- GraphQL resolvers.

Sinais:

- stack trace Node;
- `MongoServerError`;
- `SequelizeDatabaseError`;
- `QueryFailedError`.

## Java

Pontos de atenção:

- JDBC `Statement`;
- Hibernate HQL dinâmico;
- JPA query string;
- MyBatis;
- Spring Data custom query.

Sinais:

- stack trace Java;
- `SQLException`;
- Hibernate exceptions.

## .NET

Pontos de atenção:

- `SqlCommand` com concatenação;
- Entity Framework raw SQL;
- Dapper com interpolação incorreta;
- stored procedures;
- SQL Server.

Sinais:

- `SqlException`;
- `System.Data.SqlClient`;
- `Microsoft.Data.SqlClient`.

## Ruby

Pontos de atenção:

- Rails ActiveRecord raw SQL;
- `where` string interpolada;
- `order` dinâmico.

## Checklist por código

- [ ] Há concatenação?
- [ ] Há interpolação?
- [ ] Há raw query?
- [ ] Há bind?
- [ ] Identificador usa allow-list?
- [ ] Erros expõem query?
- [ ] Logs mostram SQL final?
- [ ] ORM está sendo usado corretamente?

## Relações

- [[05 - NoSQL e ORM Injection]]
- [[21 - SQLi em Login Busca Filtros Ordenacao e Relatorios]]
