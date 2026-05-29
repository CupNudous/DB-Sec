---
tags:
  - dbsec
  - taxonomia
  - vulnerabilidades
status: em-estudo
---

# Taxonomia de Vulnerabilidades em Bancos

## Visão geral

Vulnerabilidades em bancos de dados podem ser organizadas em famílias. Essa taxonomia ajuda a não reduzir todo o estudo a SQL Injection.

```mermaid
mindmap
  root((Vulnerabilidades em Bancos))
    Injection
      SQLi
      NoSQLi
      ORM Injection
      Stored Procedure Injection
    AuthN/AuthZ
      Senhas fracas
      Contas padrão
      Grants excessivos
      Roles mal desenhadas
      Bypass de autorização
    Configuração
      Porta exposta
      TLS ausente
      Bind inseguro
      pg_hba.conf fraco
      bindIp 0.0.0.0
    Produto
      CVEs
      Bugs em parser
      Bugs em cliente
      Bugs em extensão
      Bypass de privilégio
    Dados
      Criptografia ausente
      Backup exposto
      Dumps públicos
      Logs sensíveis
    Operação
      Patch atrasado
      Auditoria ausente
      Monitoramento fraco
      Segregação insuficiente
```

## 1. Injection

Injection ocorre quando dados externos alteram a estrutura lógica de uma consulta.

### Exemplos

- SQL Injection.
- NoSQL Injection.
- ORM Injection.
- LDAP Injection em fluxo de autenticação ligado ao banco.
- Injection em stored procedures.
- Injection em filtros dinâmicos.
- Injection em `ORDER BY`, `LIMIT`, `GROUP BY`, nomes de colunas e nomes de tabelas.

### Sinais comuns

- erro de sintaxe;
- resposta diferente para entradas logicamente equivalentes;
- tempo de resposta anormal;
- stack trace com driver;
- logs do banco contendo fragmentos de entrada do usuário;
- filtros que aceitam operadores inesperados;
- respostas que retornam mais dados do que deveriam.

### Mitigações

- prepared statements;
- query parameterization;
- allow-list para identificadores;
- separação de dados e instruções;
- least privilege;
- tratamento seguro de erros;
- logging sem vazamento de dados sensíveis.

## 2. Autenticação

Falhas de autenticação em bancos envolvem a forma como usuários, senhas, certificados, tokens ou mecanismos externos permitem conexão.

### Exemplos

- contas padrão ativas;
- senhas fracas;
- autenticação `trust` em PostgreSQL;
- MongoDB sem access control em ambiente self-managed;
- uso indevido de autenticação local;
- secrets hardcoded em aplicação;
- rotação inexistente de credenciais.

### Evidências

- configuração do SGBD;
- arquivos como `pg_hba.conf`, `my.cnf`, `mongod.conf`;
- usuários listados no banco;
- políticas de senha;
- logs de login;
- conexões aceitas sem TLS ou sem senha.

## 3. Autorização

Autorização responde à pergunta:

> Depois de autenticado, o usuário pode fazer o quê?

### Falhas comuns

- aplicação usando usuário administrador;
- grants globais;
- permissões em `PUBLIC`;
- roles herdadas sem revisão;
- acesso de leitura a dados sensíveis;
- permissões de criação de função/procedure;
- permissões de DDL desnecessárias;
- ausência de Row-Level Security quando o modelo exige isolamento por linha.

## 4. Exposição de rede

Mesmo sem bug de aplicação, um banco exposto pode aumentar muito o risco.

### Exemplos

- MySQL, PostgreSQL, MongoDB ou SQL Server exposto à internet;
- `listen_addresses='*'`;
- `bindIp: 0.0.0.0`;
- security group aberto para `0.0.0.0/0`;
- ausência de firewall;
- TLS não exigido;
- administração remota exposta.

### Evidência

- scan de portas autorizado;
- configuração de bind/listen;
- firewall/security group;
- captura de tráfego;
- teste de conexão a partir de rede não confiável.

## 5. Criptografia e proteção de dados

Criptografia não corrige SQLi, mas reduz impacto de alguns cenários.

### Em trânsito

- TLS entre aplicação e banco.
- Validação de certificado.
- Evitar downgrade de protocolo.
- Restringir TLS antigo.

### Em repouso

- TDE.
- Encryption at rest.
- Criptografia de backups.
- Gestão segura de chaves.

### Em uso ou nível de campo

- Always Encrypted.
- Client-side field level encryption.
- Queryable Encryption em cenários específicos.
- Redaction ou masking quando aplicável.

## 6. Auditoria e detecção

Sem auditoria, você pode não conseguir provar abuso ou validar correção.

### Eventos relevantes

- logins;
- falhas de autenticação;
- criação/remoção de usuários;
- alterações de privilégio;
- DDL;
- acesso a tabelas sensíveis;
- queries anômalas;
- uso de funções administrativas;
- alterações de configuração.

## 7. Vulnerabilidades de produto

São falhas registradas em CVEs ou advisories oficiais.

### Exemplos de componentes afetados

- servidor;
- cliente CLI;
- drivers;
- extensões;
- plugins;
- ferramentas de administração;
- replicação;
- conectores;
- importadores/exportadores;
- mecanismos de autenticação.

### Como estudar

1. Identifique produto e versão.
2. Leia o advisory oficial.
3. Confirme CVE e CWE quando existirem.
4. Verifique pré-condições.
5. Verifique impacto real no seu ambiente.
6. Reproduza apenas em laboratório isolado.
7. Documente patch, workaround e validação.

## 8. Backups, dumps e dados auxiliares

Bancos frequentemente vazam por artefatos auxiliares, não pelo SGBD em si.

### Exemplos

- `.sql` exposto no webroot;
- dump em bucket público;
- backup sem criptografia;
- arquivo `.env`;
- connection string em repositório;
- logs com dados sensíveis;
- snapshots em cloud com permissões fracas;
- exports CSV sem controle.

## Checklist de classificação

Ao analisar um achado, classifique:

- É falha de aplicação, banco, rede, operação ou produto?
- Exige autenticação?
- Exige privilégio específico?
- Está remotamente explorável?
- Afeta confidencialidade, integridade ou disponibilidade?
- Existe CVE?
- Existe exploit conhecido?
- Está no CISA KEV?
- Existe patch?
- Existe workaround?
- Existe evidência em logs?

## Relações com outras notas

- [[01 - Modelo Mental de Segurança em Bancos]]
- [[06 - CVEs 0-days e Disclosure]]
- [[07 - Hardening por SGBD]]
