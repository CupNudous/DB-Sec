---
tags: [evidencia, relatorio, sqli, pentest]
status: em-uso
---

# Playbooks de Evidência para SQLi

## Princípio

Evidência boa é mínima, reproduzível, contextualizada e segura.

## Error-based

Coletar:

- request base;
- request de teste;
- response com erro;
- trecho do erro;
- parâmetro;
- timestamp;
- usuário de teste;
- ambiente.

Interpretação:

```markdown
A aplicação retornou erro compatível com parser SQL ao processar o parâmetro X, indicando que a entrada alcança a construção da consulta sem tratamento adequado.
```

## Boolean-based

Coletar:

| Teste | Status | Tamanho | Trecho |
|---|---:|---:|---|
| baseline | | | |
| verdadeiro | | | |
| falso | | | |

Precisa ser reproduzível.

## Time-based

Coletar:

- baseline;
- controle negativo;
- controle positivo;
- repetições;
- média;
- desvio;
- observação sobre latência.

## ORDER BY

Coletar:

- valor válido;
- campo inexistente;
- erro ou validação;
- evidência de allow-list ausente ou presente.

## NoSQLi

Coletar:

- tipo esperado;
- tipo enviado;
- erro;
- diferença;
- evidência de query/filtro inseguro.

## ORM Injection

Coletar:

- framework;
- ponto de raw query;
- entrada controlada;
- query final em log;
- diferença de resposta.

## Second-order

Coletar:

- ponto de armazenamento;
- valor controlado;
- fluxo posterior;
- erro posterior;
- remoção do dado de teste.

## Checklist final

- [ ] Request base.
- [ ] Request de teste.
- [ ] Response base.
- [ ] Response de teste.
- [ ] Parâmetro.
- [ ] Contexto provável.
- [ ] Evidência observável.
- [ ] Impacto.
- [ ] Limitação.
- [ ] Recomendação.
- [ ] Reteste.

## Relações

- [[10 - Templates de Relatorio e Nota Tecnica]]
- [[24 - Burp Suite para SQLi e Bancos]]
