---
tags: [burp, sqli, web, ofensivo]
status: em-estudo
---

# Burp Suite para SQLi e Bancos

## Fluxo recomendado

```mermaid
flowchart TD
    A[Proxy] --> B[HTTP history]
    B --> C[Selecionar request]
    C --> D[Repeater]
    D --> E[Comparar resposta]
    E --> F[Registrar evidência]
    C --> G[Intruder controlado]
```

## HTTP history

Filtre por:

- `POST`, `PUT`, `PATCH`;
- status 500;
- JSON;
- parâmetros;
- `/api`;
- `search`;
- `filter`;
- `sort`;
- `order`;
- `report`;
- `export`.

## Repeater

Metodologia:

1. enviar baseline;
2. alterar um parâmetro por vez;
3. comparar status;
4. comparar tamanho;
5. comparar tempo;
6. registrar diferença;
7. decidir próximo teste.

## Comparer

Use para diferenças sutis:

- mensagem;
- JSON;
- tamanho;
- redirect;
- item na lista;
- booleano escondido.

## Intruder com critério

Use apenas após entender o parâmetro.

Configuração responsável:

- lista pequena;
- baixa taxa;
- uma posição por vez;
- endpoint não destrutivo;
- comparar status/tamanho.

Lista inicial segura:

```text
'
''
"
""
abc
0
-1
campo_inexistente
```

## APIs JSON

Observe:

- tipo esperado;
- campos extras;
- objetos onde deveria ser string;
- arrays;
- filtros aninhados;
- status 400 vs 500;
- stack traces.

## GraphQL

Capture:

- query;
- variables;
- operationName.

Teste:

- filtros;
- ordenação;
- tipos inválidos;
- campos não autorizados;
- mutations com conta de teste.

## Evidência

Copie request e response relevantes, removendo segredos.

Registre:

- timestamp;
- usuário de teste;
- parâmetro;
- observável;
- conclusão.

## Evite

- Active Scan sem autorização;
- Intruder agressivo;
- payloads destrutivos;
- endpoints de alteração sem entender side effect;
- exfiltração de dados reais.

## Relações

- [[29 - Playbooks de Evidencia para SQLi]]
- [[25 - sqlmap com Criterio em Escopo Autorizado]]
