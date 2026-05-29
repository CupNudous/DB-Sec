---
tags:
  - cve
  - cwe
  - zero-day
  - disclosure
  - dbsec
status: em-estudo
---

# CVEs, 0-days e Disclosure

## Diferenças fundamentais

## CWE

CWE é uma categoria de fraqueza.

Exemplos:

- CWE-89: SQL Injection.
- CWE-943: Improper Neutralization of Special Elements in Data Query Logic.
- CWE-564: SQL Injection em Hibernate.

CWE responde:

> Que tipo de erro de segurança é esse?

## CVE

CVE é um identificador para uma vulnerabilidade específica.

CVE responde:

> Qual vulnerabilidade específica foi registrada publicamente?

Exemplo conceitual:

```text
CVE-AAAA-NNNNN
Produto: X
Versão afetada: Y
Impacto: Z
Patch: disponível ou não
```

## NVD

NVD agrega metadados sobre CVEs, como:

- descrição;
- CVSS;
- CPE;
- referências;
- CWE;
- vetor de ataque;
- complexidade;
- requisitos de privilégio;
- impacto em confidencialidade, integridade e disponibilidade.

## CISA KEV

KEV significa Known Exploited Vulnerabilities.

Uma vulnerabilidade no KEV tem exploração conhecida em ambiente real. Para priorização defensiva, isso pesa muito.

## 0-day

0-day é uma vulnerabilidade explorada ou conhecida antes de existir correção amplamente disponível, ou antes de o fornecedor/usuário ter tempo razoável de defesa.

Nem todo 0-day vira CVE imediatamente. Nem todo CVE foi 0-day. Nem todo CVE tem exploit público.

## Fluxo recomendado de estudo de CVEs

```mermaid
flowchart TD
    A[Inventário de produtos e versões] --> B[Advisory oficial do fornecedor]
    B --> C[CVE.org]
    C --> D[NVD]
    D --> E[CISA KEV]
    E --> F[Exploração conhecida?]
    F -->|Sim| G[Prioridade alta]
    F -->|Não| H[Triage por exposição local]
    G --> I[Patch ou mitigação]
    H --> I
    I --> J[Validação pós-correção]
```

## Como ler um advisory

Ao ler um advisory de banco de dados, extraia:

- fornecedor;
- produto;
- componente afetado;
- versões afetadas;
- versões corrigidas;
- CVE;
- CWE;
- CVSS;
- pré-condições;
- necessidade de autenticação;
- vetor de ataque;
- impacto;
- exploit conhecido;
- patch;
- workaround;
- indicadores de exploração;
- logs relevantes;
- link oficial.

## Template de nota técnica de CVE

```markdown
# Nota Técnica - CVE-XXXX-YYYY

## Resumo
Descrição breve da vulnerabilidade.

## Produto afetado
- Produto:
- Componente:
- Versões afetadas:
- Versões corrigidas:

## Classificação
- CVE:
- CWE:
- CVSS:
- Está no CISA KEV? Sim/Não
- Exploração pública conhecida? Sim/Não/Incerto

## Pré-condições
- Exige autenticação?
- Exige privilégio específico?
- Exige feature habilitada?
- Exige exposição de rede?
- Exige interação do usuário?

## Impacto
- Confidencialidade:
- Integridade:
- Disponibilidade:
- Impacto de negócio:

## Exposição local
- Temos o produto?
- Temos a versão afetada?
- O componente está habilitado?
- Está acessível pela rede?
- Há controles compensatórios?

## Mitigação
- Patch:
- Workaround:
- Hardening adicional:

## Validação
- Como confirmar versão corrigida:
- Como verificar logs:
- Como testar sem impacto:
```

## Como estudar 0-days com responsabilidade

A pesquisa de 0-days exige postura diferente de laboratório comum.

### O que estudar

- root cause analysis;
- disclosure coordenado;
- timeline;
- patch diff em ambiente controlado;
- leitura de advisory;
- mitigação;
- detecção;
- impacto;
- lições de arquitetura.

### O que evitar fora de laboratório

- PoC operacional contra sistemas reais;
- exploração sem autorização;
- scanning massivo;
- automação de exploração;
- divulgação de detalhes antes de correção coordenada;
- coleta de dados de terceiros.

## Política de disclosure

Um processo responsável normalmente envolve:

1. validar a vulnerabilidade em ambiente autorizado;
2. coletar evidência mínima;
3. reduzir risco de exposição;
4. reportar ao fornecedor ou programa correto;
5. permitir tempo razoável para correção;
6. coordenar publicação;
7. evitar detalhes exploráveis prematuros;
8. publicar aprendizado após mitigação.

## Fontes oficiais para acompanhar

- CVE.org.
- NVD.
- CISA KEV.
- Google Project Zero.
- CERT/CC.
- FIRST PSIRT Services Framework.
- PostgreSQL Security.
- MySQL Community Vulnerability Advisories.
- Microsoft Security Update Guide.
- Oracle Critical Patch Updates.
- MongoDB Product Alerts.

Ver [[12 - Referencias]].

## Como montar rotina semanal

### Segunda-feira

- revisar advisories de fornecedores usados no laboratório;
- consultar CISA KEV;
- verificar NVD por produtos relevantes.

### Quarta-feira

- escolher um CVE para leitura profunda;
- preencher nota técnica;
- identificar pré-condições.

### Sexta-feira

- atualizar baseline de laboratório;
- aplicar patch se houver;
- documentar validação;
- registrar lições aprendidas.

## Métricas de evolução

- notas técnicas escritas;
- CVEs compreendidos sem depender de blog;
- advisories lidos direto na fonte;
- diferenças entre CVSS e risco local explicadas;
- patches aplicados em laboratório;
- mitigação validada com evidência.

## Relações com outras notas

- [[02 - Taxonomia de Vulnerabilidades em Bancos]]
- [[07 - Hardening por SGBD]]
- [[10 - Templates de Relatorio e Nota Tecnica]]
- [[12 - Referencias]]
