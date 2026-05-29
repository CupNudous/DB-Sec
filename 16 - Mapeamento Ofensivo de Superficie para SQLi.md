---
tags: [reconhecimento, sqli, web, api, ofensivo]
status: em-estudo
---

# Mapeamento Ofensivo de Superfície para SQLi

## Objetivo

Encontrar todos os pontos onde entrada do usuário pode alcançar uma consulta de banco.

## Fontes de entrada

### Query string

```text
/products?id=10
/search?q=abc
/orders?status=pending
/users?sort=name&direction=asc
```

### Path

```text
/api/users/123
/api/tenant/acme/orders
```

### Body

- formulário;
- JSON;
- XML;
- multipart;
- CSV importado.

### Cookies

- preferências;
- tenant;
- carrinho;
- feature flag;
- tracking interno.

### Headers

- `X-User-ID`;
- `X-Tenant-ID`;
- `X-Forwarded-For`;
- `User-Agent`;
- `Referer`;
- headers customizados.

### APIs modernas

- GraphQL;
- WebSocket;
- gRPC transcoded;
- endpoints REST com filtros complexos.

## Rotas de alta prioridade

Priorize:

- login;
- busca;
- filtro;
- relatório;
- exportação;
- autocomplete;
- lookup;
- dashboard;
- admin;
- billing;
- invoices;
- usuários;
- permissões;
- GraphQL;
- endpoints legados;
- endpoints com erro 500.

## JavaScript e source maps

Arquivos JS podem revelar:

- rotas ocultas;
- parâmetros não visíveis;
- nomes de filtros;
- queries GraphQL;
- endpoints antigos;
- feature flags;
- validação client-side.

Comando seguro para coleta de endpoints em escopo:

```bash
curl -s https://alvo-autorizado/app.js | grep -Ei "api|graphql|search|filter|sort|order|admin|debug"
```

## Swagger/OpenAPI

Procure por:

```text
/swagger
/api-docs
/openapi.json
/v3/api-docs
/docs
```

Extraia:

- endpoints;
- tipos;
- parâmetros;
- enums;
- exemplos de request;
- autenticação.

## Mapeamento com Burp

No HTTP history, filtre por:

- status 500;
- métodos POST/PUT/PATCH;
- responses JSON;
- parâmetros;
- termos `search`, `filter`, `sort`, `order`, `report`, `export`.

Tabela recomendada:

| Rota | Método | Auth | Parâmetros | Função | Prioridade |
|---|---|---|---|---|---|
| `/api/products` | GET | sim | `q`, `sort` | busca | alta |

## Fuzzing controlado

Use somente dentro do escopo:

```bash
ffuf -u https://alvo-autorizado/FUZZ -w wordlist.txt -mc all -ac -t 10 -rate 30 -of json -o ffuf.json
```

Observe:

- status incomum;
- tamanho diferente;
- redirects;
- endpoints JSON;
- mensagens de erro.

## Resultado esperado

Ao final do mapeamento, você deve ter:

- lista de rotas;
- parâmetros;
- tipos esperados;
- prioridade;
- hipótese de contexto;
- próximo teste seguro.

## Relações

- [[15 - Metodologia Ofensiva Autorizada para SQLi]]
- [[24 - Burp Suite para SQLi e Bancos]]
