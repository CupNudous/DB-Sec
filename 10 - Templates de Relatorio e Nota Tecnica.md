---
tags:
  - relatorio
  - template
  - pentest
  - dbsec
status: em-uso
---

# Templates de Relatório e Nota Técnica

## Template - Achado de SQL Injection

```markdown
# SQL Injection em [endpoint/parâmetro]

## Severidade
[Crítica/Alta/Média/Baixa] - justificar com base em impacto, exploração, autenticação e privilégios.

## Descrição
Foi identificada uma vulnerabilidade de SQL Injection no endpoint `[rota]`, por meio do parâmetro `[parâmetro]`. A falha ocorre porque a entrada fornecida pelo usuário aparenta ser incorporada à consulta SQL sem separação adequada entre dados e instruções.

## Ambiente
- URL:
- Método HTTP:
- Parâmetro:
- Usuário de teste:
- Data/hora:
- Ambiente:
- SGBD identificado ou provável:

## Evidência
### Request base
```http
[request normal]
```

### Request de teste
```http
[request de teste controlado]
```

### Resultado observado
[descrever diferença de resposta, erro, tempo ou log]

## Impacto técnico
Um atacante autenticado/não autenticado, dependendo do contexto, poderia interferir na lógica da consulta realizada pela aplicação. O impacto potencial inclui leitura indevida de dados, bypass de filtros, alteração de registros ou ampliação de acesso, dependendo dos privilégios da conta de banco utilizada pela aplicação.

## Impacto de negócio
A falha pode comprometer a confidencialidade, integridade e disponibilidade dos dados tratados pela aplicação, podendo resultar em exposição de informações sensíveis, inconsistência de dados e descumprimento de requisitos regulatórios.

## Causa-raiz provável
A aplicação aparenta construir consultas SQL de forma dinâmica a partir de entrada controlada pelo usuário, sem uso adequado de prepared statements, parametrização ou allow-list de identificadores.

## Recomendação
- Usar prepared statements e query parameterization.
- Evitar concatenação de strings para construção de SQL.
- Usar allow-list para nomes de colunas, ordenação e identificadores dinâmicos.
- Revisar permissões do usuário de banco usado pela aplicação.
- Remover mensagens de erro verbosas do frontend.
- Habilitar logs e auditoria adequados.
- Criar testes automatizados de regressão para o caso identificado.

## Validação da correção
A correção deve ser considerada efetiva quando:
- a entrada de teste passa a ser tratada como dado;
- não há alteração da lógica da consulta;
- não há erro SQL exposto;
- logs confirmam uso de query parametrizada ou equivalente;
- testes de regressão não reproduzem a falha.
```

## Template - Achado de NoSQL Injection

```markdown
# NoSQL Injection em [endpoint/campo]

## Severidade
[Crítica/Alta/Média/Baixa]

## Descrição
Foi identificada uma possível NoSQL Injection no endpoint `[rota]`, no campo `[campo]`. A aplicação aparenta aceitar estruturas ou operadores de consulta onde deveria aceitar apenas valores escalares, permitindo alteração da lógica do filtro enviado ao banco.

## Evidência
- Endpoint:
- Método:
- Campo:
- Tipo esperado:
- Tipo aceito indevidamente:
- Diferença observada:

## Impacto
A falha pode permitir bypass de filtros, enumeração de dados ou autenticação indevida, dependendo da consulta afetada e das permissões do usuário do banco.

## Recomendação
- Validar schema de entrada.
- Rejeitar objetos onde se espera string/número/boolean.
- Aplicar allow-list de campos e operadores permitidos.
- Não repassar corpo JSON diretamente ao banco.
- Aplicar RBAC no banco.
- Habilitar access control, TLS e auditoria quando aplicável.
```

## Template - Nota técnica de CVE

```markdown
# Nota Técnica - [CVE-ID]

## Resumo executivo
[Explicar em poucas linhas o risco, produto afetado e ação recomendada.]

## Informações gerais
- CVE:
- Produto:
- Fornecedor:
- Componente:
- CWE:
- CVSS:
- Fonte oficial:
- Data de publicação:
- Última atualização:

## Versões afetadas
- Versões vulneráveis:
- Versões corrigidas:
- Branches suportadas:
- Componentes opcionais afetados:

## Pré-condições
- Exige autenticação?
- Exige privilégio?
- Exige rede?
- Exige configuração específica?
- Exige interação?
- Exploração remota?
- Exploração local?

## Impacto
- Confidencialidade:
- Integridade:
- Disponibilidade:
- Possível impacto de negócio:

## Exposição no ambiente analisado
- O produto existe no ambiente?
- A versão é afetada?
- O componente está habilitado?
- Está exposto?
- Há controles compensatórios?
- Há logs disponíveis?

## Priorização
- Está no CISA KEV?
- Há exploração pública?
- Há PoC pública?
- Há exploit ativo reportado?
- Há ativo crítico afetado?
- Prioridade final:

## Correção
- Patch recomendado:
- Workaround:
- Mitigação temporária:
- Plano de rollback:

## Validação
- Como verificar versão:
- Como verificar configuração:
- Como verificar logs:
- Evidência esperada após patch:
```

## Template - Reteste

```markdown
# Reteste - [Nome do achado]

## Identificação
- Achado:
- Data do teste original:
- Data do reteste:
- Responsável:
- Ambiente:

## Correção informada
[Descrever a correção aplicada pelo time.]

## Procedimento de reteste
[Descrever os passos usados para revalidar.]

## Resultado
- [ ] Corrigido
- [ ] Parcialmente corrigido
- [ ] Não corrigido
- [ ] Não foi possível validar

## Evidência
[Adicionar requests, responses, logs, prints ou comandos.]

## Observações
[Registrar impactos residuais ou melhorias recomendadas.]
```

## Template - Plano de hardening

```markdown
# Plano de Hardening - [SGBD]

## Escopo
- Produto:
- Versão:
- Ambiente:
- Instância:
- Responsável:

## Estado atual
- Rede:
- Autenticação:
- Autorização:
- TLS:
- Logs:
- Auditoria:
- Backups:
- Patching:

## Riscos identificados
1. [Risco]
2. [Risco]
3. [Risco]

## Controles recomendados
| Controle | Prioridade | Justificativa | Evidência esperada |
|---|---|---|---|
| | | | |

## Plano de execução
1. [Ação]
2. [Ação]
3. [Ação]

## Plano de validação
- Verificar versão.
- Verificar configuração.
- Testar conexão.
- Testar logs.
- Testar permissões.
- Revisar exposição de rede.

## Critérios de aceite
- [ ] Sem exposição indevida.
- [ ] TLS aplicado.
- [ ] Usuários revisados.
- [ ] Privilégios mínimos.
- [ ] Logs úteis.
- [ ] Backups protegidos.
```

## Relações com outras notas

- [[09 - Checklist de Testes Autorizados]]
- [[06 - CVEs 0-days e Disclosure]]
- [[07 - Hardening por SGBD]]
