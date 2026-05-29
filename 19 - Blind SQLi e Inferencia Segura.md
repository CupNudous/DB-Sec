---
tags: [blind-sqli, inferencia, ofensivo, laboratorio]
status: em-estudo
---

# Blind SQLi e Inferência Segura

## Conceito

Blind SQLi ocorre quando o resultado da query não aparece diretamente, mas pode ser inferido por efeitos indiretos.

## Canais de inferência

- conteúdo;
- status;
- tamanho;
- redirect;
- mensagem;
- tempo;
- side effect controlado;
- log.

## Boolean-based

Compara condição verdadeira e falsa.

Evidência:

- resposta muda de forma reproduzível;
- tamanho muda;
- status muda;
- item aparece ou desaparece.

Modelo de registro:

```markdown
| Teste | Status | Tamanho | Observação |
|---|---:|---:|---|
| baseline | | | |
| verdadeiro | | | |
| falso | | | |
```

## Time-based

Requer cuidado com ruído.

Metodologia:

1. medir baseline;
2. medir controle negativo;
3. medir controle positivo em laboratório;
4. repetir poucas vezes;
5. comparar média;
6. parar ao obter evidência suficiente.

Comando para medir:

```bash
curl -s -o /dev/null -w "status=%{http_code} size=%{size_download} time=%{time_total}\n" "https://alvo-autorizado/endpoint?id=1"
```

## Out-of-band

Só usar se explicitamente autorizado.

Requisitos:

- infraestrutura controlada;
- domínio/servidor próprio;
- autorização;
- saída de rede permitida;
- função compatível.

## Cuidados

- cache pode distorcer resultado;
- latência pode gerar falso positivo;
- WAF pode alterar resposta;
- rate limit pode induzir erro;
- sessão expirada pode confundir.

## Validação forte

Uma blind SQLi fica forte quando:

- há baseline;
- há controle verdadeiro/falso;
- diferença é reproduzível;
- ruído foi considerado;
- logs/código corroboram;
- impacto mínimo foi demonstrado.

## Relações

- [[04 - SQL Injection - Avancado]]
- [[25 - sqlmap com Criterio em Escopo Autorizado]]
- [[29 - Playbooks de Evidencia para SQLi]]
