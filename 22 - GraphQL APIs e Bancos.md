---
tags: [graphql, api, dbsec, ofensivo]
status: em-estudo
---

# GraphQL, APIs e Bancos

## Modelo mental

GraphQL normalmente não é a causa direta. O risco aparece no resolver, service, ORM ou query builder.

```mermaid
flowchart LR
    A[Query GraphQL] --> B[Resolver]
    B --> C[Service]
    C --> D[ORM/Query Builder]
    D --> E[Banco]
```

## Superfície

- endpoint `/graphql`;
- queries;
- mutations;
- variables;
- fragments;
- aliases;
- filtros;
- ordenação;
- paginação;
- nested objects;
- erros;
- introspection.

## Filtros

Perguntas:

- campos filtráveis são allow-list?
- filtros aceitam campos internos?
- operadores são permitidos?
- resolver repassa filtro direto?
- autorização é por objeto?

## Ordenação

Preferir enum:

```graphql
enum ProductSort {
  NAME
  CREATED_AT
  PRICE
}
```

Backend mapeia enum para coluna real.

## Mutations

Testar com cuidado:

- mass assignment;
- second-order injection;
- campos persistidos;
- validação;
- autorização.

## Introspection

Em escopo autorizado, pode revelar:

- tipos;
- queries;
- mutations;
- argumentos;
- filtros;
- enums.

Nem sempre é achado isolado. O impacto depende do contexto.

## SQLi em resolver

Risco típico:

```javascript
db.query(`SELECT * FROM products ORDER BY ${args.sort}`)
```

Correção:

- enum no schema;
- allow-list server-side;
- bind parameters para valores;
- autorização por objeto.

## Checklist

- [ ] Introspection avaliada conforme escopo.
- [ ] Queries sensíveis mapeadas.
- [ ] Mutations testadas com conta de teste.
- [ ] Filtros allow-list.
- [ ] Ordenação allow-list.
- [ ] Autorização por objeto.
- [ ] Limite de profundidade.
- [ ] Limite de complexidade.
- [ ] Erros não vazam query.

## Relações

- [[05 - NoSQL e ORM Injection]]
- [[23 - NoSQL Injection Ofensivo]]
