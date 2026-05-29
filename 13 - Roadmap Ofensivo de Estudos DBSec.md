---
tags: [dbsec, sqli, ofensivo, roadmap, estudos]
status: em-uso
---

# Roadmap Ofensivo de Estudos DBSec

## Objetivo

Este roadmap organiza o estudo de vulnerabilidades em bancos de dados com foco ofensivo autorizado. A ideia é evoluir de fundamentos para exploração controlada, análise de impacto, leitura de CVEs e escrita profissional de evidências.

## Fase 1 - Base técnica indispensável

Estude primeiro:

- SQL básico e intermediário;
- `SELECT`, `WHERE`, `JOIN`, `UNION`, `ORDER BY`, `GROUP BY`, `LIMIT/OFFSET`;
- tipos de dados;
- funções de agregação;
- permissões, usuários e roles;
- prepared statements;
- ORMs e query builders;
- arquitetura app -> API -> ORM/driver -> banco.

Notas relacionadas:

- [[01 - Modelo Mental de Segurança em Bancos]]
- [[03 - SQL Injection - Fundamentos]]
- [[11 - Glossario]]

## Fase 2 - SQL Injection clássica

Foco:

- error-based SQLi;
- union-based SQLi em laboratório;
- boolean-based blind SQLi;
- time-based blind SQLi;
- second-order SQLi;
- SQLi em `ORDER BY`, `LIMIT`, filtros e relatórios.

Prática:

- PortSwigger Web Security Academy;
- DVWA;
- WebGoat;
- Juice Shop;
- Burp Repeater;
- comparação de responses.

Notas relacionadas:

- [[04 - SQL Injection - Avancado]]
- [[15 - Metodologia Ofensiva Autorizada para SQLi]]
- [[17 - Contextos de Injeção e Payloads de Baixo Impacto]]
- [[19 - Blind SQLi e Inferencia Segura]]

## Fase 3 - SQLi moderna em APIs

Foco:

- JSON;
- REST;
- GraphQL;
- filtros complexos;
- paginação;
- ordenação;
- query builders;
- ORM Injection;
- multi-tenant;
- BOLA/IDOR confundido com SQLi.

Notas relacionadas:

- [[21 - SQLi em Login Busca Filtros Ordenacao e Relatorios]]
- [[22 - GraphQL APIs e Bancos]]
- [[05 - NoSQL e ORM Injection]]

## Fase 4 - NoSQL Injection e bancos não relacionais

Foco:

- MongoDB;
- filtros JSON;
- operadores;
- validação de tipo;
- schema validation;
- Mongoose;
- RBAC;
- access control.

Notas relacionadas:

- [[23 - NoSQL Injection Ofensivo]]

## Fase 5 - Ferramentas ofensivas

Foco:

- Burp Suite;
- curl;
- jq;
- ffuf controlado;
- sqlmap com critério;
- scripts Python para comparação de responses;
- logs de aplicação e banco.

Notas relacionadas:

- [[24 - Burp Suite para SQLi e Bancos]]
- [[25 - sqlmap com Criterio em Escopo Autorizado]]
- [[34 - Cheatsheet de Requests e Observaveis]]

## Fase 6 - Impacto e pós-exploração controlada

Foco:

- permissões efetivas;
- grants;
- roles;
- least privilege;
- RLS;
- leitura vs escrita;
- impacto por SGBD;
- evidência sem acessar dados indevidos.

Notas relacionadas:

- [[28 - Privilegios Impacto e Pos-Exploracao Controlada em Bancos]]
- [[33 - Matriz de Severidade para Vulnerabilidades em Bancos]]

## Fase 7 - CVEs, 0-days e pesquisa aplicada

Foco:

- advisory oficial;
- CVE;
- CWE;
- NVD;
- CISA KEV;
- patch diff;
- pré-condições;
- reprodução segura em laboratório;
- nota técnica.

Notas relacionadas:

- [[06 - CVEs 0-days e Disclosure]]
- [[32 - Estudo Ofensivo Responsavel de CVEs de Banco]]

## Cronograma sugerido de 8 semanas

| Semana | Foco | Entregável |
|---|---|---|
| 1 | SQL + prepared statements | nota de fundamentos |
| 2 | SQLi error-based e union em lab | writeup de lab |
| 3 | blind SQLi | evidência comparativa |
| 4 | ORDER BY, filtros, second-order | checklist preenchido |
| 5 | NoSQLi, ORM, GraphQL | mini relatório |
| 6 | Burp, sqlmap, automação controlada | playbook |
| 7 | privilégios e impacto | matriz de severidade |
| 8 | CVEs e nota técnica | nota técnica completa |
