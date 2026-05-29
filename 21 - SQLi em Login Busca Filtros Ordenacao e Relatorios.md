---
tags: [sqli, web, login, filtros, relatorios, ofensivo]
status: em-estudo
---

# SQLi em Login, Busca, Filtros, Ordenação e Relatórios

## Login

Login é crítico porque consulta usuários, senha, status, tenant e MFA.

O que testar com conta de teste:

- erro com caracteres especiais;
- diferença entre usuário existente e inexistente;
- mensagens;
- tempo;
- rate limit;
- lockout;
- logs;
- MFA;
- query no backend quando disponível.

Não use contas reais.

## Busca

Busca geralmente usa:

- `LIKE`;
- full-text;
- filtros compostos;
- ordenação;
- paginação;
- highlight.

Entradas comuns:

```text
q
search
term
keyword
query
```

Observe:

- número de resultados;
- erro;
- tamanho;
- tempo;
- retorno de dados fora do esperado.

## Filtros

Entradas comuns:

```text
status
type
category
price_min
price_max
date_start
date_end
tenant
user_id
```

Riscos:

- arrays em `IN (...)`;
- datas concatenadas;
- enums sem allow-list;
- filtros JSON repassados;
- filtros salvos.

## Ordenação

Entradas comuns:

```text
sort
order
order_by
direction
field
column
```

Defesa esperada:

- enum;
- allow-list;
- mapeamento server-side.

## Paginação

Entradas comuns:

```text
page
per_page
limit
offset
take
skip
```

Riscos:

- cast incorreto;
- DoS por limite alto;
- SQLi numérica;
- enumeração massiva.

## Relatórios

Relatórios são ricos em risco porque combinam:

- filtros dinâmicos;
- joins;
- exportação;
- agrupamento;
- dados sensíveis;
- permissões administrativas.

Testes seguros:

- campo inválido;
- tipo inválido;
- data inválida;
- filtro salvo controlado;
- ordenação inválida;
- exportação com dados de teste.

## Autocomplete

Endpoints de autocomplete podem vazar dados ou ter busca insegura:

```text
/api/users/autocomplete?q=a
/api/customers/lookup?term=jo
```

Verifique:

- autorização;
- rate limit;
- resposta mínima;
- erro com caracteres especiais;
- logs.

## Relações

- [[16 - Mapeamento Ofensivo de Superficie para SQLi]]
- [[17 - Contextos de Injeção e Payloads de Baixo Impacto]]
