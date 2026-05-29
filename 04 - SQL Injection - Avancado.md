---
tags:
  - sqli
  - avancado
  - pentest
  - laboratorio
status: em-estudo
---

# SQL Injection - Avançado

## Objetivo

Esta nota aprofunda SQL Injection além do básico, com foco em raciocínio técnico, validação segura, observabilidade e mitigação. Use somente em laboratório, CTF, bug bounty em escopo ou pentest autorizado.

## Modelo de análise avançado

Antes de escolher payload, identifique:

1. **Contexto da entrada**
   - string;
   - número;
   - identificador;
   - JSON;
   - array;
   - cláusula `ORDER BY`;
   - cláusula `LIMIT`;
   - filtro de busca;
   - stored procedure;
   - query raw em ORM.

2. **Banco provável**
   - MySQL/MariaDB;
   - PostgreSQL;
   - SQL Server;
   - Oracle;
   - SQLite;
   - outro.

3. **Canal de observação**
   - conteúdo da resposta;
   - erro;
   - tempo;
   - side effect;
   - log;
   - canal externo;
   - diferença de cache;
   - comportamento assíncrono.

4. **Permissões da conta**
   - somente leitura;
   - escrita;
   - DDL;
   - funções perigosas;
   - acesso a schemas internos;
   - admin.

5. **Controles existentes**
   - parametrização;
   - WAF;
   - validação;
   - allow-list;
   - ORM;
   - RLS;
   - least privilege;
   - logs;
   - rate limit.

## Tipos avançados

### 1. Blind SQLi

Blind SQLi ocorre quando o resultado da query não aparece diretamente na resposta.

#### Boolean-based

A aplicação responde de forma diferente para condições verdadeiras e falsas.

Evidência útil:

- conteúdo muda;
- item aparece/desaparece;
- status code muda;
- tamanho da resposta muda;
- mensagem muda;
- redirect muda.

#### Time-based

A diferença aparece no tempo de resposta.

Cuidados:

- medir baseline;
- repetir várias vezes;
- considerar latência;
- usar atrasos pequenos em laboratório;
- nunca usar carga alta;
- evitar testes em produção sem autorização explícita.

#### O que registrar

- request normal;
- request de condição verdadeira;
- request de condição falsa;
- diferença observada;
- tempo médio;
- desvio;
- ambiente;
- hipótese confirmada ou descartada.

### 2. Second-order SQLi

A injeção é armazenada e executada depois.

#### Fluxo típico

```mermaid
sequenceDiagram
    participant U as Usuário
    participant A as Aplicação
    participant DB as Banco
    participant ADM as Painel/Admin

    U->>A: envia dado persistente
    A->>DB: salva dado
    ADM->>A: acessa relatório/painel
    A->>DB: monta query com dado salvo
    DB-->>A: comportamento anômalo
```

#### Onde procurar

- nome de usuário;
- nome de empresa;
- endereço;
- descrição;
- tags;
- comentários;
- campos customizados;
- metadados;
- filtros salvos;
- templates de relatório;
- importação de planilhas;
- logs consultáveis.

#### Evidência esperada

- a falha só aparece em outro fluxo;
- o dado persistido influencia consulta posterior;
- logs mostram query construída com dado armazenado;
- a rota inicial não apresenta erro.

### 3. SQLi em `ORDER BY`

Esse caso é comum porque nomes de colunas não são valores parametrizáveis do mesmo jeito.

#### Exemplo vulnerável

```python
query = f"SELECT * FROM products ORDER BY {sort}"
```

#### Defesa correta

```python
sort_map = {
    "name": "name",
    "price": "price",
    "created": "created_at"
}

direction_map = {
    "asc": "ASC",
    "desc": "DESC"
}

sort_sql = sort_map.get(sort_user)
direction_sql = direction_map.get(direction_user)

if not sort_sql or not direction_sql:
    raise ValueError("Ordenação inválida")

query = f"SELECT * FROM products ORDER BY {sort_sql} {direction_sql}"
```

#### Evidência de risco

- parâmetro altera ordenação;
- valores inesperados geram erro;
- resposta aceita expressões no lugar de coluna;
- não existe allow-list.

### 4. SQLi em `LIMIT` e paginação

Paginação costuma receber números, mas ainda pode ser perigosa se concatenada.

Pontos de atenção:

- `page`;
- `limit`;
- `offset`;
- `per_page`;
- `take`;
- `skip`.

Mitigação:

- converter para inteiro;
- definir mínimo e máximo;
- parametrizar quando suportado;
- rejeitar valores inválidos;
- impor limite máximo de registros.

### 5. SQLi em stored procedures

Stored procedure não é automaticamente segura.

Risco aparece quando a procedure monta SQL dinâmico internamente.

#### Exemplo conceitual vulnerável

```sql
-- Exemplo didático
EXEC('SELECT * FROM users WHERE name = ''' + @name + '''')
```

#### Defesa

- usar parâmetros;
- evitar SQL dinâmico;
- allow-list para identificadores;
- executar com privilégio mínimo;
- auditar chamadas sensíveis.

### 6. SQLi em ORM

ORM reduz risco quando usado corretamente, mas não impede:

- raw queries;
- HQL/JPQL dinâmico;
- filtros string-based;
- `orderBy` livre;
- query builders com concatenação;
- escape manual incorreto.

Ver [[05 - NoSQL e ORM Injection]].

### 7. WAF bypass e canonicalização

Em estudo avançado, é importante entender que filtros baseados em deny-list são frágeis.

Conceitos:

- normalização;
- encoding;
- comentários;
- variação de caixa;
- espaços alternativos;
- concatenação;
- funções equivalentes;
- diferença entre parser do WAF e parser do banco.

Uso adequado: entender por que a defesa correta é parametrização e allow-list, não depender de WAF.

## Fingerprinting de banco

Fingerprinting é a identificação do SGBD por:

- erro;
- função suportada;
- sintaxe;
- comportamento de concatenação;
- comentários;
- tabelas de sistema;
- cabeçalhos;
- stack traces;
- mensagens do driver;
- nomes de exceções.

### Cuidados

Não dependa de um único sinal. Frameworks, proxies e drivers podem mascarar mensagens.

## Critérios de validação

Uma SQLi deve ser promovida a achado quando houver evidência suficiente.

### Evidência fraca

- apenas erro genérico;
- apenas bloqueio de WAF;
- apenas diferença não reproduzível;
- apenas intuição.

### Evidência média

- erro de banco reproduzível;
- diferença booleana reproduzível;
- logs indicam query alterada;
- teste em laboratório confirma comportamento.

### Evidência forte

- prova controlada de alteração da lógica da query;
- evidência em request/response;
- evidência em logs;
- identificação do sink no código;
- reprodução consistente;
- impacto demonstrado sem exfiltração indevida.

## Uso de sqlmap com critério

`sqlmap` é útil, mas deve ser usado com cautela.

### Quando considerar

- escopo explicitamente autorizado;
- evidência manual razoável;
- ambiente de teste ou janela aprovada;
- autorização para tráfego automatizado;
- rate limit configurado;
- impacto compreendido.

### Quando não usar

- sem evidência mínima;
- alvo fora de escopo;
- produção sensível sem aprovação;
- endpoint com operações destrutivas;
- risco de carga indevida;
- ausência de autorização para automação.

### Abordagem segura

1. Confirmar manualmente a hipótese.
2. Salvar request específico.
3. Limitar escopo.
4. Evitar testes destrutivos.
5. Registrar logs.
6. Validar impacto mínimo necessário.
7. Parar ao obter evidência suficiente.

## Relato técnico de SQLi avançada

Um bom relatório deve responder:

- onde está o parâmetro vulnerável?
- em qual contexto SQL ele entra?
- qual evidência mostra alteração da consulta?
- o teste foi feito em ambiente autorizado?
- o impacto depende de quais permissões?
- quais dados poderiam ser afetados?
- como corrigir em código?
- como reduzir impacto no banco?
- como validar a correção?

## Mini-checklist avançado

- [ ] Identifiquei o contexto da entrada.
- [ ] Diferenciei string, número e identificador.
- [ ] Verifiquei se há resposta, erro, tempo ou side effect.
- [ ] Comparei baseline.
- [ ] Evitei testes de alto impacto.
- [ ] Verifiquei permissões do usuário de banco.
- [ ] Busquei evidência em logs.
- [ ] Confirmei se há prepared statements.
- [ ] Avaliei allow-list para identificadores.
- [ ] Avaliei second-order.
- [ ] Avaliei ORM/raw query.
- [ ] Documentei mitigação.
- [ ] Validei correção.

## Relações com outras notas

- [[03 - SQL Injection - Fundamentos]]
- [[05 - NoSQL e ORM Injection]]
- [[09 - Checklist de Testes Autorizados]]
- [[10 - Templates de Relatorio e Nota Tecnica]]
