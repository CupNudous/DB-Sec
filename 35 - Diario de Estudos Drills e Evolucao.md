---
tags: [estudos, drills, evolucao, dbsec]
status: em-uso
---

# Diário de Estudos, Drills e Evolução

## Métricas

Acompanhe:

- tempo até primeira hipótese útil;
- falsos positivos;
- qualidade da evidência;
- clareza de causa-raiz;
- qualidade da mitigação;
- uso de Burp;
- uso de sqlmap;
- leitura de advisory;
- escrita de relatório.

## Template de sessão

```markdown
# Sessão - AAAA-MM-DD

## Tema
-

## Objetivo
-

## Material usado
-

## Lab ou alvo autorizado
-

## Testes realizados
1.
2.
3.

## Evidências obtidas
-

## Hipóteses descartadas
-

## Erros que cometi
-

## O que aprendi
-

## Como generalizar
-

## Próximo drill
-
```

## Drill 1 - Classificar contexto

Escolha 20 parâmetros e classifique:

- origem;
- tipo;
- função;
- contexto provável;
- teste seguro;
- evidência esperada.

## Drill 2 - Baseline

Para 10 endpoints:

- status;
- tamanho;
- tempo;
- alteração de um parâmetro;
- diferença.

## Drill 3 - Leitura de erro

Classifique 10 erros:

- SQL;
- ORM;
- validação;
- WAF;
- aplicação;
- autenticação.

## Drill 4 - CVE semanal

1. escolher CVE;
2. ler advisory;
3. preencher nota;
4. definir pré-condições;
5. definir mitigação.

## Drill 5 - Anti-loop

```markdown
## Estado atual
-

## Testes já feitos
-

## Por que estagnou
-

## Hipóteses descartadas
-

## Pivot escolhido
-
```

## Níveis

- Nível 1: reconhece SQLi básica.
- Nível 2: classifica contexto e valida blind.
- Nível 3: avalia impacto por privilégios.
- Nível 4: analisa CVEs e patch diff.

## Relações

- [[30 - Laboratorios Ofensivos Guiados]]
- [[13 - Roadmap Ofensivo de Estudos DBSec]]
