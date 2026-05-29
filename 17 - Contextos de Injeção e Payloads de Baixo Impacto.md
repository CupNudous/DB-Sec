---
tags: [sqli, payloads, contexto, laboratorio, ofensivo]
status: em-estudo
---

# Contextos de Injeção e Payloads de Baixo Impacto

## Objetivo

Escolher testes com base no contexto da entrada, sem causar impacto desnecessário.

## Payload de baixo impacto

Um bom teste inicial:

- não altera dados;
- não remove registros;
- não cria usuários;
- não executa comandos;
- não gera carga;
- é reproduzível;
- testa uma hipótese clara.

## Contexto string

Exemplo conceitual:

```sql
WHERE email = '<entrada>'
```

Sondas iniciais em laboratório:

```text
'
''
"
""
```

Evidência esperada:

- erro de sintaxe;
- resposta diferente;
- validação rejeitando corretamente;
- log de exceção.

## Contexto numérico

Exemplo:

```sql
WHERE id = <entrada>
```

Sondas iniciais:

```text
1
2
0
-1
abc
```

Observe:

- cast;
- erro;
- diferença de resposta;
- validação server-side.

## Contexto LIKE

Exemplo:

```sql
WHERE name LIKE '%<entrada>%'
```

Observe:

- wildcard altera resultados?
- caracteres especiais quebram busca?
- `%` e `_` são escapados?
- busca respeita autorização?

## Contexto ORDER BY

Exemplo:

```sql
ORDER BY <entrada>
```

Sondas seguras:

```text
name
created_at
campo_inexistente
```

Evidência:

- erro para campo inexistente pode indicar concatenação;
- sistema seguro deve usar allow-list.

## Contexto direction

Exemplo:

```sql
ORDER BY name <entrada>
```

Valores esperados:

```text
asc
desc
invalid
```

`invalid` deve ser rejeitado antes de chegar ao banco.

## Contexto LIMIT/OFFSET

Sondas:

```text
1
10
100
0
-1
abc
999999
```

Observe:

- validação de inteiro;
- limite máximo;
- risco de consumo de recurso;
- erro de cast.

## Contexto JSON

Riscos:

- path JSON dinâmico;
- operador vindo do usuário;
- filtro repassado para query builder;
- campo controlando tipo ou função.

## Contexto persistido

Second-order SQLi:

1. usuário salva valor;
2. valor é usado depois em relatório/painel/job;
3. erro aparece em outro fluxo.

Campos interessantes:

- nome;
- empresa;
- descrição;
- tags;
- filtros salvos;
- comentários;
- templates.

## Tabela de decisão

| Contexto | Teste inicial | Evidência | Próximo passo |
|---|---|---|---|
| String | delimitador | erro/diferença | boolean/error |
| Número | tipo inválido | cast/erro | condição controlada |
| ORDER BY | campo inválido | erro/validação | allow-list |
| LIMIT | alto/negativo | erro/limite | validação |
| JSON | tipo inesperado | erro/cast | schema |
| Persistido | valor controlado | erro posterior | second-order |

## Evite no teste inicial

- dump;
- escrita;
- delays altos;
- stacked queries;
- execução de comando;
- automação agressiva;
- payload em endpoint destrutivo.

## Relações

- [[04 - SQL Injection - Avancado]]
- [[19 - Blind SQLi e Inferencia Segura]]
