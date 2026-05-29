---
tags:
  - glossario
  - dbsec
  - sqli
status: referencia
---

# Glossário

## Advisory

Comunicado oficial de fornecedor ou entidade de segurança sobre vulnerabilidade, correção, impacto ou mitigação.

## Allow-list

Lista explícita de valores permitidos. Em segurança de banco, é essencial para nomes de colunas, direções de ordenação, nomes de tabelas e operadores aceitos.

## Blind SQL Injection

SQL Injection em que o resultado da consulta não aparece diretamente na resposta, mas pode ser inferido por diferenças de conteúdo, status, tamanho, tempo ou side effects.

## Boolean-based SQLi

Tipo de blind SQLi em que condições verdadeiras e falsas geram respostas diferentes.

## CVE

Common Vulnerabilities and Exposures. Identificador público de vulnerabilidade específica.

## CWE

Common Weakness Enumeration. Classificação de fraquezas de software, como CWE-89 para SQL Injection.

## CISA KEV

Catálogo de vulnerabilidades conhecidas como exploradas em ambiente real. Ajuda na priorização defensiva.

## DBMS / SGBD

Sistema Gerenciador de Banco de Dados. Exemplos: PostgreSQL, MySQL, SQL Server, Oracle Database, MongoDB.

## Error-based SQLi

SQL Injection em que mensagens de erro do banco ajudam a confirmar ou explorar a falha.

## Hardening

Processo de reduzir superfície de ataque por configuração segura, privilégio mínimo, atualização, logs, criptografia e segmentação.

## Injection

Classe de vulnerabilidades em que dados externos são interpretados como instrução ou alteram a lógica de um interpretador.

## Least privilege

Princípio de conceder apenas as permissões necessárias para uma função.

## NoSQL Injection

Injection em consultas de bancos não relacionais, frequentemente por aceitação indevida de operadores ou objetos em filtros JSON.

## NVD

National Vulnerability Database. Base do NIST que agrega metadados de CVEs.

## ORM

Object-Relational Mapping. Camada que mapeia objetos da aplicação para tabelas relacionais. Ajuda na segurança quando usada corretamente, mas não elimina injection por si só.

## ORM Injection

Injection em linguagem ou mecanismo de consulta de ORM, como HQL, JPQL, raw queries ou query builders inseguros.

## Out-of-band SQLi

SQL Injection confirmada por canal externo, como DNS ou HTTP, em laboratório preparado e autorizado.

## Prepared statement

Forma de execução em que a estrutura da consulta é definida separadamente dos parâmetros, reduzindo risco de injection.

## Query parameterization

Técnica de passar valores do usuário como parâmetros, não como concatenação de string na consulta.

## RLS

Row-Level Security. Controle de acesso por linha, útil em cenários multi-tenant ou isolamento por usuário.

## Second-order SQLi

SQL Injection em que a entrada é armazenada primeiro e executada posteriormente em outro fluxo.

## SGBD

Sistema Gerenciador de Banco de Dados.

## SQL Injection

Vulnerabilidade em que entrada controlada pelo usuário altera consulta SQL feita pela aplicação.

## SQLi

Abreviação de SQL Injection.

## Stacked queries

Execução de múltiplas instruções SQL em uma mesma entrada. O suporte depende do SGBD, driver e configuração.

## TDE

Transparent Data Encryption. Criptografia transparente de dados em repouso em alguns SGBDs.

## Time-based SQLi

Blind SQLi em que a confirmação ocorre por diferença de tempo de resposta.

## Union-based SQLi

SQL Injection que usa combinação de resultados para fazer a aplicação retornar dados de outra consulta compatível.

## WAF

Web Application Firewall. Pode bloquear padrões de ataque, mas não substitui correção em código e parametrização.

## 0-day

Vulnerabilidade explorada ou conhecida antes de correção amplamente disponível ou antes de tempo razoável para defesa.
