---
tags:
  - dbsec
  - sqli
  - pentest
  - estudos
  - obsidian/moc
status: em-estudo
---

# MOC - Vulnerabilidades em Bancos de Dados e SQL Injection

Esta base foi organizada para estudo técnico, pentest autorizado, bug bounty em escopo permitido, laboratório, CTF e pesquisa aplicada em segurança ofensiva responsável.

O objetivo não é memorizar payloads. O objetivo é construir um modelo mental sólido para entender:

- como vulnerabilidades surgem em bancos de dados;
- como uma aplicação transforma entrada do usuário em consulta;
- como validar uma hipótese de SQL Injection sem gerar impacto desnecessário;
- como diferenciar SQLi, NoSQLi, ORM Injection, falhas de autenticação, autorização, configuração, exposição e bugs de produto;
- como ler CVEs, advisories, KEV e material de fornecedor;
- como propor mitigação, hardening e evidência de correção.

## Ordem recomendada de leitura

1. [[01 - Modelo Mental de Segurança em Bancos]]
2. [[02 - Taxonomia de Vulnerabilidades em Bancos]]
3. [[03 - SQL Injection - Fundamentos]]
4. [[04 - SQL Injection - Avancado]]
5. [[05 - NoSQL e ORM Injection]]
6. [[06 - CVEs 0-days e Disclosure]]
7. [[07 - Hardening por SGBD]]
8. [[08 - Laboratorio Pratico]]
9. [[09 - Checklist de Testes Autorizados]]
10. [[10 - Templates de Relatorio e Nota Tecnica]]
11. [[11 - Glossario]]
12. [[12 - Referencias]]

## Mapa rápido

```mermaid
flowchart TD
    A[Entrada do usuário] --> B[Aplicação]
    B --> C[Camada de acesso a dados]
    C --> D[Consulta SQL / NoSQL / ORM]
    D --> E[SGBD]
    E --> F[Dados, privilégios, funções, logs]
    F --> G[Impacto técnico]
    G --> H[Impacto de negócio]
```

## Como estudar esta base

Para cada tópico, mantenha três anotações paralelas:

1. **Conceito**: o que é, por que existe e qual é o modelo mental.
2. **Evidência**: como eu observaria isso em request, response, log, código ou configuração.
3. **Mitigação**: como reduzir a probabilidade e o impacto.

## Trilha prática sugerida

```mermaid
flowchart LR
    A[OWASP e fundamentos] --> B[PortSwigger Academy]
    B --> C[DVWA / WebGoat / Juice Shop]
    C --> D[Laboratorio com MySQL/PostgreSQL/MongoDB]
    D --> E[Hardening]
    E --> F[Leitura de CVEs e advisories]
    F --> G[Notas tecnicas e relatorios]
```

## Critério de domínio

Você está dominando o assunto quando consegue:

- explicar a causa-raiz de uma falha sem depender de payload específico;
- classificar a vulnerabilidade em CWE/CVE quando aplicável;
- reproduzir com segurança em laboratório;
- indicar evidência esperada e evidência obtida;
- propor correção em código e hardening no banco;
- validar que a correção realmente eliminou a falha;
- escrever um relatório técnico profissional.


## Camada ofensiva expandida

A base agora inclui uma trilha com foco em exploração autorizada, validação de impacto e coleta de evidência:

- [[13 - Roadmap Ofensivo de Estudos DBSec]]
- [[14 - MOC Ofensivo - Trilha de Exploracao Autorizada]]
- [[15 - Metodologia Ofensiva Autorizada para SQLi]]
- [[16 - Mapeamento Ofensivo de Superficie para SQLi]]
- [[17 - Contextos de Injeção e Payloads de Baixo Impacto]]
- [[18 - Fingerprinting de SGBD em Testes Autorizados]]
- [[19 - Blind SQLi e Inferencia Segura]]
- [[20 - SQL Injection por SGBD]]
- [[21 - SQLi em Login Busca Filtros Ordenacao e Relatorios]]
- [[22 - GraphQL APIs e Bancos]]
- [[23 - NoSQL Injection Ofensivo]]
- [[24 - Burp Suite para SQLi e Bancos]]
- [[25 - sqlmap com Criterio em Escopo Autorizado]]
- [[26 - WAF Filtros e Canonicalizacao]]
- [[27 - Stored Procedures Functions e Queries Dinamicas]]
- [[28 - Privilegios Impacto e Pos-Exploracao Controlada em Bancos]]
- [[29 - Playbooks de Evidencia para SQLi]]
- [[30 - Laboratorios Ofensivos Guiados]]
- [[31 - Aplicacoes por Linguagem e Framework]]
- [[32 - Estudo Ofensivo Responsavel de CVEs de Banco]]
- [[33 - Matriz de Severidade para Vulnerabilidades em Bancos]]
- [[34 - Cheatsheet de Requests e Observaveis]]
- [[35 - Diario de Estudos Drills e Evolucao]]
- [[36 - Backlog de Novas Notas para Expandir]]

```mermaid
flowchart TD
    A[Mapeamento] --> B[Contexto]
    B --> C[Sondas seguras]
    C --> D[Validação manual]
    D --> E[Automação criteriosa]
    E --> F[Impacto mínimo]
    F --> G[Evidência]
    G --> H[Relatório]
    H --> I[Reteste]
```
