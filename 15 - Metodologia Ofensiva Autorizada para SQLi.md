---
tags: [sqli, ofensivo, metodologia, pentest]
status: em-estudo
---

# Metodologia Ofensiva Autorizada para SQLi

## Ideia central

A exploração autorizada de SQL Injection não começa com payload. Começa com contexto.

O objetivo é provar, com o menor impacto possível, que uma entrada controlada pelo usuário altera a lógica de uma consulta executada pelo banco.

## Fluxo macro

```mermaid
flowchart TD
    A[Confirmar escopo] --> B[Mapear superfície]
    B --> C[Identificar entradas]
    C --> D[Classificar contexto]
    D --> E[Sondas de baixo impacto]
    E --> F{Há diferença observável?}
    F -->|Não| G[Pivotar]
    F -->|Sim| H[Validar manualmente]
    H --> I[Medir impacto mínimo]
    I --> J[Coletar evidência]
    J --> K[Relatório e reteste]
```

## 1. Confirmar escopo

Registre:

- alvo;
- ambiente;
- rotas permitidas;
- usuários de teste;
- janela;
- restrições de automação;
- restrições de payload;
- endpoints proibidos;
- critérios de parada.

## 2. Mapear superfície

Procure entradas em:

- parâmetros GET;
- formulários POST;
- JSON;
- cookies;
- headers;
- path parameters;
- GraphQL variables;
- WebSocket;
- upload/importação;
- filtros salvos;
- relatórios;
- dashboards.

Ver [[16 - Mapeamento Ofensivo de Superficie para SQLi]].

## 3. Classificar contexto

Para cada entrada, pergunte:

- ela é string, número, boolean, objeto ou array?
- vai para `WHERE`, `LIKE`, `ORDER BY`, `LIMIT` ou stored procedure?
- é usada imediatamente ou persistida para uso posterior?
- altera dados, busca dados ou apenas ordena?
- há autenticação?
- há autorização por objeto?
- qual é o observável: erro, conteúdo, tamanho, tempo ou log?

## 4. Usar sondas de baixo impacto

Sondas iniciais devem:

- não alterar dados;
- não acessar dados sensíveis;
- não gerar carga;
- testar uma hipótese por vez;
- produzir evidência comparável.

Exemplos de categorias de sonda:

- delimitadores;
- tipos inválidos;
- campos inexistentes em ordenação;
- valores fora de enum;
- comparação de booleanos;
- baseline de tempo.

Detalhes em [[17 - Contextos de Injeção e Payloads de Baixo Impacto]].

## 5. Validar com evidência independente

Não basta “parece SQLi”. Busque dois ou mais sinais:

- erro SQL;
- diferença booleana reproduzível;
- diferença temporal com baseline;
- log de query;
- stack trace de ORM/driver;
- código vulnerável;
- evidência de ausência de parametrização.

## 6. Medir impacto mínimo

Impacto deve ser provado sem abuso.

Preferir:

- dados fictícios;
- conta de teste;
- ambiente de homologação;
- registro próprio;
- tabela de teste;
- evidência de permissão por metadata;
- prova de alteração da lógica, não dump de dados.

## 7. Documentar

Um achado precisa responder:

- onde está?
- qual parâmetro?
- qual contexto?
- qual evidência?
- qual impacto?
- quais limites do teste?
- como corrigir?
- como validar correção?

## Critérios de pivot

Pivotar quando:

- o parâmetro não influencia resposta;
- três testes não geram observável novo;
- o erro é de validação, não de banco;
- WAF bloqueia antes da aplicação;
- o fluxo parece second-order;
- a falha parece NoSQL/ORM/GraphQL;
- a hipótese virou chute.

## Relações

- [[16 - Mapeamento Ofensivo de Superficie para SQLi]]
- [[29 - Playbooks de Evidencia para SQLi]]
- [[35 - Diario de Estudos Drills e Evolucao]]
