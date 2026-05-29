---
tags: [cve, banco, ofensivo, pesquisa]
status: em-estudo
---

# Estudo Ofensivo Responsável de CVEs de Banco

## Objetivo

Estudar CVEs de banco entendendo root cause, pré-condições, impacto e mitigação.

## Fluxo

```mermaid
flowchart TD
    A[Escolher CVE] --> B[Advisory oficial]
    B --> C[Versões afetadas]
    C --> D[Pré-condições]
    D --> E[Lab]
    E --> F[Reprodução segura]
    F --> G[Patch]
    G --> H[Reteste]
    H --> I[Nota técnica]
```

## Campos da nota

```markdown
# CVE Study

## Identificação
- CVE:
- Produto:
- Versão afetada:
- Versão corrigida:
- Componente:

## Classificação
- CWE:
- CVSS:
- KEV:
- Exploit público:

## Pré-condições
- Autenticação:
- Privilégio:
- Configuração:
- Rede:
- Interação:

## Root cause
-

## Reprodução em lab
-

## Impacto mínimo
-

## Patch
-

## Detecção
-

## Lições ofensivas
-

## Lições defensivas
-
```

## Critérios de escolha

Priorize CVEs com:

- advisory oficial claro;
- versão reproduzível em lab;
- patch documentado;
- análise pública;
- relação com SGBDs estudados.

## Patch diff

Perguntas:

- qual arquivo mudou?
- qual validação foi adicionada?
- qual função foi alterada?
- havia parser, privilege check ou sanitização?
- houve teste novo?

## CISA KEV

Se está no KEV:

- prioridade sobe;
- procurar IoCs;
- validar exposição;
- recomendar patch urgente.

## Cuidados

- não executar PoC desconhecida sem revisar;
- não testar em alvo real;
- não usar exploit opaco;
- não publicar detalhe explorável sem coordenação.

## Relações

- [[06 - CVEs 0-days e Disclosure]]
- [[12 - Referencias]]
