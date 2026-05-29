---
tags:
  - checklist
  - pentest
  - dbsec
  - sqli
status: em-uso
---

# Checklist de Testes Autorizados

Use este checklist em laboratório, CTF, bug bounty em escopo ou pentest contratado.

## 1. Preparação

- [ ] O alvo está em escopo?
- [ ] Tenho autorização para testar?
- [ ] Há janela de teste?
- [ ] Há restrição de automação?
- [ ] Há restrição de payload?
- [ ] Há ambiente de homologação?
- [ ] Há contato de emergência?
- [ ] Há critérios de parada?
- [ ] Logs podem ser acessados?
- [ ] Existe backup ou snapshot?

## 2. Mapeamento da superfície

### Web/API

- [ ] Rotas.
- [ ] Métodos HTTP.
- [ ] Parâmetros GET.
- [ ] Parâmetros POST.
- [ ] JSON body.
- [ ] Cookies.
- [ ] Headers.
- [ ] Uploads.
- [ ] GraphQL.
- [ ] WebSocket.
- [ ] Endpoints internos expostos.
- [ ] Arquivos JavaScript.
- [ ] Source maps.
- [ ] Swagger/OpenAPI.
- [ ] Mensagens de erro.

### Banco

- [ ] SGBD provável.
- [ ] Versão.
- [ ] Driver.
- [ ] ORM.
- [ ] Query builder.
- [ ] Usuário de banco da aplicação.
- [ ] Permissões.
- [ ] Logs.
- [ ] Auditoria.
- [ ] TLS.
- [ ] Exposição de rede.

## 3. Testes iniciais de SQLi

Para cada parâmetro suspeito:

- [ ] Comparar entrada válida vs inválida.
- [ ] Verificar alteração de status.
- [ ] Verificar alteração de tamanho.
- [ ] Verificar alteração de conteúdo.
- [ ] Verificar erro.
- [ ] Verificar tempo.
- [ ] Verificar logs.
- [ ] Identificar contexto: string, número, identificador.
- [ ] Identificar se é GET, POST, JSON, cookie ou header.
- [ ] Registrar baseline.

## 4. Testes por contexto

### String

- [ ] Testar delimitador simples em ambiente autorizado.
- [ ] Observar erro ou diferença.
- [ ] Comparar com entrada escapada/normal.
- [ ] Verificar se há parametrização.

### Numérico

- [ ] Testar valores numéricos válidos.
- [ ] Testar valor não numérico.
- [ ] Observar cast/erro.
- [ ] Verificar validação server-side.

### Identificador

- [ ] Campo de ordenação usa allow-list?
- [ ] Direção `asc/desc` usa allow-list?
- [ ] Nome de coluna é controlável?
- [ ] Nome de tabela é controlável?
- [ ] Há erro ao enviar campo inexistente?

## 5. Blind SQLi

- [ ] Há diferença booleana?
- [ ] A diferença é reproduzível?
- [ ] Há ruído de cache?
- [ ] Há variação de sessão?
- [ ] A diferença aparece em log?
- [ ] Foi evitada carga excessiva?
- [ ] Foi registrada evidência mínima suficiente?

## 6. Time-based SQLi

- [ ] Baseline medido.
- [ ] Controle negativo medido.
- [ ] Controle positivo medido em lab.
- [ ] Repetições suficientes.
- [ ] Latência considerada.
- [ ] Atraso pequeno.
- [ ] Sem impacto em produção.
- [ ] Evidência documentada.

## 7. Second-order SQLi

- [ ] Campos persistentes identificados.
- [ ] Fluxo posterior identificado.
- [ ] Usuário/role que consome dado identificado.
- [ ] Evidência no fluxo posterior.
- [ ] Logs analisados.
- [ ] Dados de teste removidos após validação.

## 8. NoSQL Injection

- [ ] Endpoint aceita JSON?
- [ ] Campo string aceita objeto?
- [ ] Operadores são aceitos?
- [ ] Há validação de schema?
- [ ] `req.body` é repassado inteiro?
- [ ] Filtros são allow-list?
- [ ] MongoDB access control está habilitado?
- [ ] RBAC reduz impacto?

## 9. ORM Injection

- [ ] Há raw query?
- [ ] Há concatenação?
- [ ] HQL/JPQL é dinâmico?
- [ ] `orderBy` é controlável?
- [ ] Filtros são montados por string?
- [ ] Query final aparece em log?
- [ ] Há allow-list para identificadores?
- [ ] Há bind parameters?

## 10. Hardening

- [ ] Conta da aplicação tem privilégio mínimo.
- [ ] Sem admin/db_owner/superuser desnecessário.
- [ ] TLS exigido.
- [ ] Banco não exposto publicamente.
- [ ] Logs habilitados.
- [ ] Auditoria de eventos sensíveis.
- [ ] Backups protegidos.
- [ ] Patches atualizados.
- [ ] Advisories monitorados.

## 11. Critérios para promover achado

Promova para achado quando houver:

- [ ] reprodução consistente;
- [ ] evidência técnica clara;
- [ ] parâmetro e rota identificados;
- [ ] impacto plausível demonstrado com segurança;
- [ ] causa-raiz provável;
- [ ] mitigação recomendável;
- [ ] severidade justificada.

## 12. Critérios de descarte

Descarte ou rebaixe quando:

- [ ] diferença não é reproduzível;
- [ ] erro é apenas validação de input;
- [ ] não há evidência de chegada ao banco;
- [ ] WAF bloqueia, mas app não parece vulnerável;
- [ ] impacto não é demonstrável;
- [ ] comportamento é esperado;
- [ ] logs contradizem hipótese.

## 13. Evidência mínima para relatório

- [ ] URL/rota.
- [ ] Método.
- [ ] Parâmetro.
- [ ] Request original.
- [ ] Request de teste.
- [ ] Response comparativa.
- [ ] Timestamp.
- [ ] Usuário/sessão de teste.
- [ ] Ambiente.
- [ ] Impacto.
- [ ] Recomendação.
- [ ] Evidência de correção, se reteste.

## Relações com outras notas

- [[04 - SQL Injection - Avancado]]
- [[08 - Laboratorio Pratico]]
- [[10 - Templates de Relatorio e Nota Tecnica]]
