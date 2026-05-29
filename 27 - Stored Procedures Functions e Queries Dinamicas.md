---
tags: [stored-procedure, sqli, dbsec, ofensivo]
status: em-estudo
---

# Stored Procedures, Functions e Queries Dinâmicas

## Mito

Stored procedure não elimina SQLi automaticamente.

Ela é segura quando usa parâmetros corretamente. É perigosa quando monta SQL dinâmico com concatenação.

## Padrão perigoso

```sql
-- Exemplo conceitual
EXEC('SELECT * FROM users WHERE name = ''' + @name + '''')
```

## Onde procurar

- relatórios;
- dashboards;
- filtros dinâmicos;
- importadores;
- jobs;
- rotinas administrativas;
- procedures chamadas por API;
- functions com privilégio elevado.

## Riscos

### SQL dinâmico

Perguntas:

- há concatenação?
- valores são bindados?
- identificadores usam allow-list?
- logs mostram query final?

### Privilégio elevado

Perguntas:

- executa como owner?
- usa `SECURITY DEFINER`?
- usuário da aplicação pode chamar?
- acessa tabelas sensíveis?
- há auditoria?

### Second-order

Fluxo comum:

1. usuário salva filtro;
2. filtro fica no banco;
3. job/procedure usa filtro;
4. SQL dinâmico executa depois.

## Checklist

- [ ] Procedure recebe entrada do usuário.
- [ ] Existe SQL dinâmico.
- [ ] Há concatenação.
- [ ] Há allow-list.
- [ ] Há bind parameters.
- [ ] Há privilégio elevado.
- [ ] Há logs.
- [ ] Há auditoria.
- [ ] Há chamada via aplicação.

## Mitigação

- evitar SQL dinâmico;
- parametrizar;
- allow-list para identificadores;
- reduzir privilégios;
- revisar owner;
- auditar chamadas;
- validar entrada antes da procedure.

## Relações

- [[04 - SQL Injection - Avancado]]
- [[28 - Privilegios Impacto e Pos-Exploracao Controlada em Bancos]]
