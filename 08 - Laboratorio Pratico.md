---
tags:
  - laboratorio
  - docker
  - dbsec
  - sqli
status: em-estudo
---

# Laboratório Prático

## Objetivo

Montar um ambiente local e controlado para estudar:

- SQL Injection;
- NoSQL Injection;
- comportamento de diferentes SGBDs;
- logs;
- hardening;
- validação de mitigação;
- leitura de CVEs em versões específicas;
- auditoria e evidências.

## Arquitetura sugerida

```mermaid
flowchart LR
    W[Workstation] --> B[Burp Suite Community]
    W --> Z[OWASP ZAP opcional]
    B --> A1[DVWA]
    B --> A2[WebGoat]
    B --> A3[Juice Shop]
    A1 --> M[MySQL]
    A2 --> P[PostgreSQL]
    A3 --> N[MongoDB]
    W --> L[Logs / Capturas / Notas Obsidian]
```

## Regras do laboratório

- Não expor containers diretamente à internet.
- Usar rede Docker local.
- Usar dados fictícios.
- Criar snapshots ou reset rápido.
- Registrar evidência antes e depois da correção.
- Separar ambiente vulnerável de ambiente hardened.
- Não reutilizar senhas reais.
- Não colocar secrets em repositório público.

## Ferramentas

- Docker e Docker Compose.
- Burp Suite Community.
- OWASP ZAP.
- Wireshark.
- curl/httpie.
- jq.
- Python requests.
- DVWA.
- WebGoat.
- OWASP Juice Shop.
- MySQL.
- PostgreSQL.
- MongoDB.
- SQL Server ou Oracle Free, quando quiser ampliar.

## Estrutura de diretórios sugerida

```text
dbsec-lab/
├── docker-compose.yml
├── apps/
│   ├── dvwa/
│   ├── juice-shop/
│   └── webgoat/
├── db/
│   ├── mysql/
│   ├── postgres/
│   └── mongodb/
├── logs/
├── evidence/
├── notes/
└── scripts/
```

## Lab 1 - Observação de SQLi clássica

### Objetivo

Entender como uma entrada altera a resposta de uma consulta vulnerável.

### Ambiente

- DVWA;
- nível de segurança baixo;
- MySQL local;
- Burp interceptando requests.

### Procedimento

1. Acesse a funcionalidade de SQL Injection.
2. Envie uma entrada válida.
3. Capture request e response.
4. Envie uma entrada inválida simples.
5. Observe erro, tamanho da resposta, status e conteúdo.
6. Registre evidência.
7. Suba nível de segurança.
8. Compare comportamento.
9. Leia o código vulnerável e o código mitigado.

### Evidência esperada

- diferença de resposta;
- erro ou comportamento anômalo no nível vulnerável;
- redução ou eliminação da falha no nível mitigado.

### Aprendizado

- contexto da entrada;
- diferença entre erro e exploração;
- valor de evidência reproduzível;
- importância de parametrização.

## Lab 2 - Blind SQLi

### Objetivo

Entender diferença booleana sem retorno direto de dados.

### Procedimento

1. Escolha lab da PortSwigger Academy de blind SQLi.
2. Identifique o ponto de entrada.
3. Defina baseline.
4. Compare condição verdadeira e falsa.
5. Registre diferença observável.
6. Explique por que a aplicação está vulnerável.
7. Escreva mitigação.

### Evidência esperada

- duas respostas diferentes de forma reproduzível;
- hipótese técnica clara;
- sem necessidade de exfiltração real para comprovar causa-raiz em estudo.

## Lab 3 - Time-based SQLi

### Objetivo

Aprender a validar tempo com cuidado.

### Cuidados

- usar atraso pequeno;
- repetir medições;
- comparar baseline;
- não gerar carga;
- usar apenas lab.

### Métrica

Registre:

```text
baseline médio:
teste controle:
teste com atraso:
número de repetições:
desvio observado:
conclusão:
```

## Lab 4 - NoSQL Injection

### Objetivo

Entender como operadores em JSON podem alterar lógica de consulta.

### Ambiente

- aplicação Node.js simples;
- MongoDB local;
- endpoint de login ou busca;
- validação de schema ativável/desativável.

### Procedimento

1. Crie endpoint que recebe JSON.
2. Teste versão insegura que repassa objeto inteiro.
3. Teste versão segura que converte tipos e usa allow-list.
4. Compare respostas.
5. Ative access control no MongoDB.
6. Observe diferença de impacto.

## Lab 5 - Hardening comparativo

### Objetivo

Comparar banco vulnerável e banco hardened.

### Variáveis

- TLS ligado/desligado;
- usuário admin vs usuário mínimo;
- bind local vs bind amplo;
- logs desligados vs logs úteis;
- access control desligado vs ligado;
- patch antigo vs patch atual em ambiente isolado.

### Resultado esperado

Uma tabela como:

| Controle | Antes | Depois | Evidência |
|---|---|---|---|
| TLS | ausente | exigido | captura/cliente |
| Privilégio | admin | mínimo | grants |
| Rede | 0.0.0.0 | rede interna | config |
| Logs | insuficiente | habilitado | arquivo de log |

## Lab 6 - Nota técnica de CVE

### Objetivo

Treinar leitura de advisory.

### Procedimento

1. Escolha um CVE de banco.
2. Leia advisory oficial.
3. Leia NVD.
4. Verifique se está no KEV.
5. Identifique versões afetadas.
6. Identifique pré-condições.
7. Preencha template de nota técnica.
8. Simule plano de patch.
9. Defina validação.

## Evidências para salvar

- request e response;
- prints de configuração;
- logs;
- versão do SGBD;
- comandos de verificação;
- hash de arquivos se aplicável;
- diff de código vulnerável vs seguro;
- checklist preenchido;
- conclusão.

## Relações com outras notas

- [[03 - SQL Injection - Fundamentos]]
- [[04 - SQL Injection - Avancado]]
- [[05 - NoSQL e ORM Injection]]
- [[07 - Hardening por SGBD]]
- [[09 - Checklist de Testes Autorizados]]
