---
tags:
  - nosql
  - orm
  - injection
  - dbsec
status: em-estudo
---

# NoSQL e ORM Injection

## Ideia central

Injection não é sinônimo de SQL. O problema real é permitir que entrada externa altere a lógica de uma consulta.

Isso também acontece em:

- MongoDB;
- query builders;
- ORMs;
- HQL;
- JPQL;
- GraphQL resolvers;
- filtros JSON;
- APIs que aceitam operadores.

## NoSQL Injection

### Exemplo de risco conceitual

Uma aplicação recebe JSON e repassa diretamente ao banco:

```json
{
  "username": "alice",
  "password": "senha"
}
```

Se a aplicação aceitar operadores inesperados no mesmo objeto, o usuário pode alterar a semântica da consulta.

### Padrão vulnerável

```javascript
// Exemplo didático vulnerável
db.users.findOne(req.body)
```

Problema: o corpo inteiro do usuário vira filtro de consulta.

### Padrão defensivo

```javascript
// Exemplo defensivo
const username = String(req.body.username || "");
const password = String(req.body.password || "");

db.users.findOne({
  username: username,
  password_hash: hash(password)
});
```

Melhor ainda:

- validar schema;
- rejeitar objetos onde se esperava string;
- usar allow-list de campos;
- não aceitar operadores vindos do usuário;
- separar filtros públicos de filtros internos.

## Sinais de NoSQL Injection

- endpoint aceita JSON;
- campo que deveria ser string aceita objeto;
- filtros aceitam operadores;
- login se comporta de forma anômala;
- resposta muda quando tipo do campo muda;
- erro menciona MongoDB, BSON, query operator, cast ou schema validation;
- ausência de validação de schema.

## Vetores comuns em MongoDB

- login;
- busca;
- filtros avançados;
- APIs administrativas;
- parâmetros como `where`, `filter`, `query`;
- objetos JSON enviados diretamente;
- arrays de filtros;
- operadores em campos aninhados.

## Mitigação em NoSQL

- validação rígida de tipo;
- schema validation;
- allow-list de campos;
- conversão explícita para string/número/boolean;
- bloquear objetos em campos escalares;
- não repassar `req.body` diretamente;
- RBAC no banco;
- TLS;
- bind seguro;
- auditing quando disponível.

## ORM Injection

ORM Injection ocorre quando a aplicação usa ORM, mas ainda cria consulta dinâmica insegura.

## Mito comum

> “Usar ORM elimina SQL Injection.”

Isso é falso.

ORM ajuda quando:

- usa métodos parametrizados;
- não monta query raw;
- não concatena strings;
- controla tipos;
- separa identificadores de valores.

ORM falha quando:

- usa raw SQL com concatenação;
- usa HQL/JPQL dinâmico;
- deixa usuário controlar `orderBy`;
- deixa usuário escolher campo arbitrário;
- concatena cláusulas `where`;
- permite filtros complexos sem validação.

## Exemplo vulnerável com query raw

```python
# Exemplo didático vulnerável
User.objects.raw("SELECT * FROM users WHERE email = '" + email + "'")
```

## Exemplo defensivo

```python
# Exemplo defensivo
User.objects.filter(email=email)
```

## Exemplo de risco em ordenação

```javascript
// Exemplo conceitual vulnerável
model.findAll({
  order: [[req.query.sort, req.query.direction]]
});
```

Se `sort` e `direction` não tiverem allow-list, podem introduzir comportamento perigoso ou erro.

## Defesa com allow-list

```javascript
const allowedSort = {
  name: "name",
  created: "createdAt",
  email: "email"
};

const allowedDirection = {
  asc: "ASC",
  desc: "DESC"
};

const sort = allowedSort[req.query.sort];
const direction = allowedDirection[req.query.direction];

if (!sort || !direction) {
  throw new Error("Parâmetro de ordenação inválido");
}

model.findAll({
  order: [[sort, direction]]
});
```

## O que testar em ORM

- existe uso de raw query?
- parâmetros são bindados?
- `orderBy` recebe entrada direta?
- nomes de coluna vêm do usuário?
- há filtros salvos?
- há query builder com concatenação?
- há GraphQL resolver montando filtro diretamente?
- há erro de ORM que vaza query?
- há logs mostrando SQL final?
- há validação de schema nos DTOs?

## GraphQL e filtros

GraphQL frequentemente aceita objetos de filtro ricos.

Riscos:

- filtros muito permissivos;
- campos internos expostos;
- operadores aceitos sem controle;
- autorização apenas no resolver principal;
- ausência de autorização por objeto;
- query final montada dinamicamente.

Checklist:

- introspection está habilitada em produção?
- resolvers fazem autorização por objeto?
- filtros são allow-list?
- campos sensíveis são excluídos?
- há limite de profundidade e complexidade?
- query final é parametrizada?

## Relação com Broken Access Control

Nem toda falha em filtro é injection.

Exemplo:

```text
GET /api/orders?user_id=123
```

Se trocar `user_id` para outro usuário retorna dados, pode ser IDOR/BOLA, não SQLi.

A diferença:

- SQLi altera a lógica da query.
- IDOR/BOLA usa a lógica esperada, mas sem autorização correta.

## Critério de evidência

### NoSQL Injection validada

- campo aceita operador onde deveria aceitar valor;
- resposta muda de forma controlada;
- logs mostram filtro alterado;
- código confirma repasse inseguro de objeto;
- validação de tipo ausente.

### ORM Injection validada

- raw query com entrada controlada;
- query builder concatena trecho de consulta;
- identificador dinâmico sem allow-list;
- erro confirma alteração de sintaxe;
- logs mostram SQL final inseguro.

## Relações com outras notas

- [[03 - SQL Injection - Fundamentos]]
- [[04 - SQL Injection - Avancado]]
- [[07 - Hardening por SGBD]]
- [[09 - Checklist de Testes Autorizados]]
