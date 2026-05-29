---
tags:
  - dbsec
  - fundamentos
  - modelo-mental
status: em-estudo
---

# Modelo Mental de Segurança em Bancos

## Ideia central

Uma vulnerabilidade em banco de dados raramente é apenas “um problema do banco”. Na prática, ela costuma surgir da interação entre:

- entrada controlada pelo usuário;
- aplicação;
- framework ou ORM;
- driver;
- query builder;
- permissões do usuário de banco;
- configuração do SGBD;
- exposição de rede;
- ausência de logs;
- ausência de patch;
- falta de segmentação;
- falhas de desenho da aplicação.

Por isso, em pentest ou estudo, pense sempre no caminho completo:

```mermaid
flowchart TD
    U[Usuário / atacante em laboratório] --> I[Input]
    I --> A[Aplicação]
    A --> V[Validação / normalização]
    V --> Q[Construção da consulta]
    Q --> D[Driver / ORM]
    D --> S[SGBD]
    S --> P[Permissões]
    S --> L[Logs / auditoria]
    S --> R[Resposta / erro / tempo / side effect]
```

## A pergunta principal

Sempre que estudar uma vulnerabilidade, pergunte:

> Em que ponto dados foram confundidos com instruções?

Essa pergunta vale para:

- SQL Injection;
- NoSQL Injection;
- ORM Injection;
- command injection via função do banco;
- abuso de stored procedure;
- consulta dinâmica insegura;
- identificadores dinâmicos mal validados;
- filtros montados por concatenação;
- operadores NoSQL aceitos diretamente do JSON do usuário.

## Diferença entre falha de aplicação e falha de banco

### Falha de aplicação

Ocorre quando a aplicação constrói consultas de forma insegura ou concede privilégios excessivos ao usuário de banco.

Exemplos:

- concatenar strings para montar SQL;
- aceitar campo `sort` do usuário e inserir diretamente no `ORDER BY`;
- aceitar objeto JSON e repassar direto ao MongoDB;
- usar ORM com query raw sem parametrização;
- usar conta de banco com privilégio de admin na aplicação.

### Falha de banco ou produto

Ocorre quando há uma vulnerabilidade no próprio SGBD, cliente, biblioteca, extensão, plugin, protocolo ou ferramenta oficial.

Exemplos:

- bug em parser;
- falha em cliente CLI;
- erro em extensão;
- falha em módulo de autenticação;
- bypass de privilégio;
- falha em componente de replicação;
- falha em ferramenta administrativa.

## Fluxo de análise técnica

Ao receber um alvo, aplicação, endpoint, código ou evidência, organize assim:

### 1. Fato observado

O que realmente foi visto?

Exemplos:

- endpoint `/api/products?id=1`;
- parâmetro `id`;
- resposta muda quando o parâmetro muda;
- erro de banco apareceu;
- aplicação usa PostgreSQL;
- usuário de banco tem permissões de escrita.

### 2. Hipótese

O que pode estar acontecendo?

Exemplos:

- o parâmetro pode compor uma consulta SQL;
- o campo `sort` pode ser inserido como identificador;
- o corpo JSON pode ser repassado para MongoDB sem allow-list;
- o login pode ser vulnerável a enumeração ou bypass lógico.

### 3. Teste seguro

Qual é o menor teste que gera evidência sem causar impacto?

Exemplos:

- inserir delimitador simples e observar erro;
- comparar entrada normal com entrada inválida;
- verificar diferença de resposta;
- verificar logs do app e do banco em laboratório;
- testar com payload de baixo impacto em ambiente autorizado.

### 4. Evidência esperada

O que confirmaria a hipótese?

Exemplos:

- erro de sintaxe SQL;
- diferença booleana controlada;
- alteração de tempo em ambiente de laboratório;
- query log contendo entrada do usuário;
- stack trace com driver ou ORM;
- resposta de autorização inconsistente.

### 5. Decisão

Com base no resultado:

- continuar;
- ajustar o teste;
- pivotar;
- descartar a hipótese.

## Três níveis de impacto

### Impacto na aplicação

- bypass de login;
- acesso a dados de outro usuário;
- alteração indevida de estado;
- extração de informações sensíveis;
- quebra de regra de negócio.

### Impacto no banco

- leitura de tabelas;
- alteração de registros;
- deleção de dados;
- enumeração de schema;
- execução de funções perigosas;
- abuso de permissões;
- escalada dentro do SGBD.

### Impacto organizacional

- vazamento de dados pessoais;
- interrupção de serviço;
- fraude;
- não conformidade;
- perda de integridade;
- dano reputacional.

## Princípio de privilégio mínimo

Mesmo se uma SQL Injection existir, o impacto depende muito da conta usada pela aplicação.

Conta ruim:

```sql
-- Exemplo conceitual inseguro
app_user = superuser / db_owner / root
```

Conta melhor:

```sql
-- Exemplo conceitual seguro
app_user possui apenas SELECT/INSERT/UPDATE necessários em tabelas específicas
sem DDL
sem administração
sem acesso a schemas sensíveis
sem permissão de criar funções perigosas
```

## O que observar em laboratório

- Logs da aplicação.
- Logs do SGBD.
- Mensagens de erro.
- Diferença de status HTTP.
- Diferença de tamanho da resposta.
- Diferença de tempo.
- Diferença de conteúdo.
- Side effects controlados.
- Permissões reais do usuário de banco.
- Configurações de rede e autenticação.

## Relações com outras notas

- [[02 - Taxonomia de Vulnerabilidades em Bancos]]
- [[03 - SQL Injection - Fundamentos]]
- [[07 - Hardening por SGBD]]
- [[09 - Checklist de Testes Autorizados]]
