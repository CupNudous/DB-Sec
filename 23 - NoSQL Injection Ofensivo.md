---
tags: [nosql, mongodb, injection, ofensivo]
status: em-estudo
---

# NoSQL Injection Ofensivo

## Ideia central

NoSQL Injection ocorre quando entrada externa controla estrutura, operador ou lógica do filtro.

## Padrão vulnerável

```javascript
// Exemplo didático vulnerável
const user = await db.collection("users").findOne(req.body)
```

Problema: todo o corpo vira query.

## Padrão seguro

```javascript
const username = String(req.body.username ?? "")
const password = String(req.body.password ?? "")

const user = await db.collection("users").findOne({
  username,
  password_hash: hash(password)
})
```

## Superfícies

- login;
- busca;
- filtro avançado;
- GraphQL resolver;
- endpoint `/query`;
- parâmetros `filter`, `where`, `query`;
- autocomplete;
- dashboards.

## Testes seguros

### Tipo inesperado

Se o campo deveria ser string, teste objeto em lab:

```json
{
  "username": {"unexpected": "object"},
  "password": "teste"
}
```

Observe:

- status 400;
- status 500;
- erro de cast;
- aceitação indevida;
- diferença de resposta.

### Campo extra

```json
{
  "username": "alice",
  "password": "teste",
  "role": "admin"
}
```

Isso pode indicar mass assignment, não necessariamente NoSQLi.

## Sinais MongoDB

- `MongoServerError`;
- `BSONError`;
- `ObjectId`;
- `CastError`;
- `Mongoose`;
- `ValidationError`.

## Mitigações

- schema validation;
- validação de tipo;
- rejeitar objetos em campos escalares;
- allow-list de campos;
- bloquear operadores não permitidos;
- não repassar `req.body`;
- RBAC;
- access control;
- TLS;
- auditing.

## NoSQLi vs Mass Assignment

NoSQLi altera consulta.

Mass assignment altera campos do modelo.

Ambas são relevantes, mas devem ser reportadas separadamente.

## Relações

- [[05 - NoSQL e ORM Injection]]
- [[22 - GraphQL APIs e Bancos]]
