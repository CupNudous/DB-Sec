---
tags: [waf, filtros, canonicalizacao, sqli, ofensivo]
status: em-estudo
---

# WAF, Filtros e Canonicalização

## Objetivo

Entender por que WAF e filtros não substituem correção em código.

## Camadas

Entre usuário e banco existem:

- browser;
- proxy;
- CDN;
- WAF;
- servidor web;
- framework;
- middleware;
- ORM;
- driver;
- SGBD.

Cada camada pode interpretar entrada de forma diferente.

## Canonicalização

Canonicalização transforma entradas equivalentes em forma normalizada.

Exemplos conceituais:

- URL encoding;
- Unicode;
- espaços alternativos;
- caixa alta/baixa;
- comentários;
- múltiplas decodificações.

## Por que deny-list falha

- contexto importa;
- cada SGBD tem sintaxe própria;
- há muitas representações;
- parser do WAF não é o parser do banco;
- filtros geram falso positivo;
- bloqueio não corrige causa-raiz.

## Defesa correta

- prepared statements;
- parametrização;
- allow-list;
- validação server-side;
- least privilege;
- tratamento de erro;
- logs;
- WAF como camada adicional.

## Teste responsável

Em escopo autorizado:

1. identifique se o WAF bloqueia;
2. registre status e headers;
3. diferencie bloqueio de correção real;
4. não busque bypass agressivo sem autorização;
5. procure evidência em logs/código.

## Sinais de WAF

- 403;
- página de bloqueio;
- headers específicos;
- ausência de log no backend;
- bloqueio por assinatura;
- comportamento diferente por payload.

## Escrita de relatório

```markdown
O WAF bloqueou a sonda utilizada, porém a análise do fluxo indica que o parâmetro ainda é concatenado em consulta SQL. Assim, o controle atual reduz exploração trivial, mas não remove a causa-raiz.
```

## Relações

- [[04 - SQL Injection - Avancado]]
- [[25 - sqlmap com Criterio em Escopo Autorizado]]
