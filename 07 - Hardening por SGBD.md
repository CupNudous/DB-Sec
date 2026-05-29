---
tags:
  - hardening
  - dbsec
  - mysql
  - postgresql
  - mssql
  - oracle
  - mongodb
status: em-estudo
---

# Hardening por SGBD

## Princípios gerais

Hardening de banco de dados segue uma lógica comum:

1. reduzir superfície de rede;
2. exigir autenticação forte;
3. aplicar least privilege;
4. criptografar tráfego;
5. proteger dados em repouso;
6. auditar eventos relevantes;
7. manter patching;
8. monitorar advisories;
9. proteger backups;
10. validar periodicamente.

```mermaid
flowchart TD
    A[Patch] --> B[Rede mínima]
    B --> C[Autenticação forte]
    C --> D[Autorização mínima]
    D --> E[TLS]
    E --> F[Criptografia em repouso]
    F --> G[Auditoria]
    G --> H[Backups seguros]
    H --> I[Monitoramento contínuo]
```

## Checklist universal

- [ ] O SGBD está em versão suportada?
- [ ] Está no último minor/patch disponível?
- [ ] A porta do banco não está exposta publicamente sem necessidade?
- [ ] O bind/listen está restrito?
- [ ] TLS está habilitado e exigido quando aplicável?
- [ ] Contas padrão foram removidas, bloqueadas ou tiveram senha alterada?
- [ ] Não há contas compartilhadas desnecessárias?
- [ ] A aplicação não usa usuário administrador?
- [ ] Grants foram revisados?
- [ ] Há separação entre usuários humanos, aplicação e rotinas?
- [ ] Auditoria está habilitada para eventos sensíveis?
- [ ] Backups estão criptografados?
- [ ] Segredos não estão em código ou repositório?
- [ ] Há processo de rotação de credenciais?
- [ ] Advisories oficiais são monitorados?

---

# PostgreSQL

## Pontos críticos

- `listen_addresses`;
- `pg_hba.conf`;
- método de autenticação;
- roles;
- privilégios em schemas;
- permissões em `PUBLIC`;
- Row-Level Security;
- SSL/TLS;
- extensões;
- logs;
- patching.

## Configurações para revisar

### Escuta de rede

```conf
# postgresql.conf
listen_addresses = 'localhost'
```

Em produção, evite `'*'` sem necessidade. Se precisar expor para rede interna, limite via firewall e `pg_hba.conf`.

### Autenticação

```conf
# pg_hba.conf
hostssl appdb app_user 10.0.0.0/24 scram-sha-256
```

Evite:

```conf
trust
md5 em ambientes novos
0.0.0.0/0 sem necessidade
```

### Roles

Modelo recomendado:

- usuário da aplicação com permissões mínimas;
- usuário de migração separado;
- usuário de leitura para relatórios;
- usuários humanos nominais;
- sem superuser para aplicação.

### Row-Level Security

Use RLS quando a regra de negócio exige isolamento por linha, como multi-tenant.

## PostgreSQL - Mini-check

- [ ] `listen_addresses` restrito.
- [ ] `pg_hba.conf` revisado.
- [ ] `scram-sha-256` preferido.
- [ ] SSL/TLS habilitado quando há rede.
- [ ] Usuário da aplicação sem superuser.
- [ ] Permissões em `PUBLIC` revisadas.
- [ ] Extensões revisadas.
- [ ] Logs de conexão e erro habilitados.
- [ ] Branch suportada e patch atual.

---

# MySQL

## Pontos críticos

- contas e hosts permitidos;
- grants;
- roles;
- `require_secure_transport`;
- TLS;
- validate password;
- plugins;
- logs;
- patching;
- exposição de rede.

## Configurações para revisar

### Transporte seguro

```conf
[mysqld]
require_secure_transport=ON
tls_version=TLSv1.2,TLSv1.3
```

### Privilégios

Evite usuários como:

```sql
'user'@'%'
```

com privilégios amplos.

Prefira:

```sql
CREATE ROLE app_readwrite;
GRANT SELECT, INSERT, UPDATE ON appdb.* TO app_readwrite;
GRANT app_readwrite TO 'app_user'@'10.0.0.%';
```

### Senhas

Avalie componente de validação de senha e política de rotação compatível com operação.

## MySQL - Mini-check

- [ ] Usuários com host restrito.
- [ ] `require_secure_transport=ON`.
- [ ] TLS moderno.
- [ ] Roles/grants mínimos.
- [ ] Sem root remoto.
- [ ] Senhas fortes.
- [ ] Logs habilitados conforme necessidade.
- [ ] Último patch aplicado.
- [ ] Advisories MySQL acompanhados.

---

# Microsoft SQL Server

## Pontos críticos

- autenticação Windows/SQL;
- `sa`;
- roles de servidor;
- roles de banco;
- TLS;
- SQL Server Audit;
- TDE;
- Always Encrypted;
- Row-Level Security;
- Surface Area Configuration;
- patching via MSRC.

## Recomendações

- desabilitar ou proteger fortemente `sa`;
- preferir autenticação integrada quando possível;
- limitar `sysadmin`;
- usar SQL Server Audit para eventos sensíveis;
- usar TDE para dados em repouso;
- considerar Always Encrypted para campos críticos;
- configurar certificados e TLS;
- reduzir features desnecessárias.

## SQL Server - Mini-check

- [ ] `sa` desabilitado ou fortemente protegido.
- [ ] `sysadmin` restrito.
- [ ] TLS configurado.
- [ ] SQL Server Audit habilitado para ações críticas.
- [ ] TDE avaliado.
- [ ] Always Encrypted avaliado para dados sensíveis.
- [ ] RLS avaliado para isolamento por linha.
- [ ] Surface area reduzida.
- [ ] MSRC monitorado.

---

# Oracle Database

## Pontos críticos

- Critical Patch Updates;
- contas padrão;
- privilégios e roles;
- Unified Auditing;
- TDE;
- Database Vault;
- DBSAT;
- listeners;
- rede;
- profiles e políticas de senha.

## Recomendações

- acompanhar Oracle Critical Patch Updates;
- bloquear ou remover contas padrão;
- revisar roles poderosas;
- aplicar least privilege;
- usar Unified Auditing;
- usar DBSAT para assessment;
- avaliar TDE;
- proteger listener;
- segregar ambientes;
- proteger backups.

## Oracle - Mini-check

- [ ] CPU aplicado.
- [ ] Contas padrão revisadas.
- [ ] Roles administrativas restritas.
- [ ] Unified Auditing configurado.
- [ ] DBSAT executado periodicamente.
- [ ] TDE avaliado.
- [ ] Listener protegido.
- [ ] Backups protegidos.
- [ ] Oracle Security Alerts monitorado.

---

# MongoDB

## Pontos críticos

- access control;
- RBAC;
- `bindIp`;
- TLS;
- auditing;
- encryption at rest;
- usuários e roles;
- exposição de rede;
- backups;
- versão.

## Configuração base

```yaml
# mongod.conf
net:
  bindIp: 127.0.0.1,10.0.0.10
  tls:
    mode: requireTLS

security:
  authorization: enabled
```

## RBAC

Crie usuários por aplicação e função. Evite usuários administrativos em aplicações.

## MongoDB - Mini-check

- [ ] Access control habilitado.
- [ ] `bindIp` restrito.
- [ ] TLS exigido quando há rede.
- [ ] RBAC aplicado.
- [ ] Usuários administrativos separados.
- [ ] Auditing avaliado.
- [ ] Encryption at rest avaliada.
- [ ] Backups protegidos.
- [ ] MongoDB Alerts monitorado.

## Relações com outras notas

- [[01 - Modelo Mental de Segurança em Bancos]]
- [[02 - Taxonomia de Vulnerabilidades em Bancos]]
- [[06 - CVEs 0-days e Disclosure]]
- [[08 - Laboratorio Pratico]]
