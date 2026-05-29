---
tags: [severidade, risco, relatorio, dbsec]
status: em-uso
---

# Matriz de Severidade para Vulnerabilidades em Bancos

## Dimensões

- explorabilidade;
- autenticação;
- privilégio;
- exposição;
- sensibilidade dos dados;
- privilégio da conta de banco;
- confidencialidade;
- integridade;
- disponibilidade;
- exploração conhecida;
- presença no KEV;
- controles compensatórios.

## Crítica

Tende a ser crítica quando:

- não exige autenticação;
- é remota;
- afeta dados sensíveis;
- conta do banco tem privilégio alto;
- permite leitura/escrita ampla;
- há exploração conhecida;
- ativo exposto.

## Alta

Tende a ser alta quando:

- exige usuário comum;
- acessa dados de outros usuários;
- altera dados relevantes;
- afeta módulo crítico;
- exploração é prática.

## Média

Tende a ser média quando:

- exige privilégio específico;
- impacto é limitado;
- há controle compensatório;
- conta do banco é restrita.

## Baixa

Tende a ser baixa quando:

- exploração é difícil;
- impacto não foi comprovado;
- dados não são sensíveis;
- exige privilégio alto.

## Fatores que aumentam severidade

- internet-facing;
- sem autenticação;
- dados pessoais/financeiros/saúde;
- multi-tenant;
- conta privilegiada;
- escrita;
- KEV;
- ausência de logs.

## Fatores que reduzem

- rede interna segmentada;
- usuário mínimo;
- RLS;
- dados fictícios;
- feature desabilitada;
- patch aplicado;
- exploração instável.

## Como justificar

Ruim:

```text
Alta porque é SQLi.
```

Melhor:

```text
Alta porque usuário autenticado comum consegue alterar a lógica de consulta em endpoint de relatório, e a conta de banco possui leitura sobre tabelas além do módulo afetado.
```

## Relações

- [[28 - Privilegios Impacto e Pos-Exploracao Controlada em Bancos]]
- [[10 - Templates de Relatorio e Nota Tecnica]]
