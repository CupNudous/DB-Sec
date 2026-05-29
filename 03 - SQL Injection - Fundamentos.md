---
tags:
  - sqli
  - web
  - fundamentos
status: em-estudo
---

# SQL Injection - Fundamentos

## Definição

SQL Injection é uma vulnerabilidade na qual uma entrada controlada pelo usuário interfere na consulta SQL feita pela aplicação ao banco de dados.

A causa-raiz geralmente é a mistura entre:

- dados;
- estrutura da consulta;
- operadores SQL;
- delimitadores;
- comentários;
- funções;
- identificadores;
- cláusulas dinâmicas.

## Exemplo conceitual vulnerável

```python
# Exemplo vulnerável para estudo
query = "SELECT id, email FROM users WHERE email = '" + email + "'"
cursor.execute(query)
```

Problema: o valor de `email` pode deixar de ser tratado como dado e passar a modificar a consulta.

## Exemplo conceitual seguro

```python
# Exemplo defensivo
query = "SELECT id, email FROM users WHERE email = %s"
cursor.execute(query, (email,))
```

Neste modelo, a estrutura da query é fixa e o valor do usuário é enviado como parâmetro.

## Onde SQLi costuma aparecer

- parâmetros GET;
- formulários POST;
- JSON;
- cookies;
- headers;
- campos de busca;
- filtros;
- ordenação;
- paginação;
- login;
- recuperação de senha;
- APIs REST;
- GraphQL resolvers;
- importação de CSV;
- campos persistidos que serão usados depois;
- rotinas administrativas;
- relatórios;
- dashboards;
- stored procedures com SQL dinâmico.

## Contextos de injeção

Nem toda SQLi acontece dentro de uma string.

### 1. Contexto string

Exemplo conceitual:

```sql
WHERE name = '<entrada>'
```

Sinais:

- delimitadores quebram a consulta;
- erro de sintaxe;
- diferença com entrada normal.

### 2. Contexto numérico

```sql
WHERE id = <entrada>
```

Sinais:

- operadores aritméticos ou booleanos podem alterar resultado;
- aspas podem não ser necessárias;
- validação de tipo ajuda, mas não substitui parametrização.

### 3. Contexto identificador

```sql
ORDER BY <campo>
```

ou:

```sql
SELECT <coluna> FROM tabela
```

Este contexto não costuma aceitar parametrização direta como valor. A defesa correta é allow-list.

Exemplo defensivo:

```python
campos_permitidos = {
    "nome": "name",
    "data": "created_at",
    "preco": "price"
}

campo_sql = campos_permitidos.get(campo_usuario)
if campo_sql is None:
    raise ValueError("Campo inválido")

query = f"SELECT * FROM products ORDER BY {campo_sql}"
```

Aqui a entrada do usuário não entra livremente no SQL. Ela apenas escolhe uma opção permitida.

## Categorias principais de SQL Injection

### 1. Error-based SQLi

A aplicação retorna erro do banco ou stack trace.

Evidência típica:

- mensagem de sintaxe SQL;
- nome do driver;
- nome da tabela;
- linha de query;
- tipo do banco;
- stack trace.

Risco: erros verbosos aceleram exploração e fingerprinting.

Mitigação:

- parametrização;
- tratamento genérico de erro no frontend;
- logs internos com rastreabilidade;
- não expor stack trace ao usuário.

### 2. Union-based SQLi

A aplicação retorna dados da consulta original e permite combinar resultados de outra consulta.

Conceitos necessários:

- número de colunas;
- tipos compatíveis;
- posição refletida na resposta;
- schema acessível;
- privilégio de leitura.

Uso recomendado: apenas em laboratório controlado ou escopo explicitamente autorizado.

### 3. Boolean-based blind SQLi

A resposta não mostra dados diretamente, mas muda conforme uma condição verdadeira ou falsa.

Sinais:

- página com conteúdo diferente;
- item aparece/desaparece;
- status muda;
- tamanho da resposta muda;
- mensagem muda.

### 4. Time-based blind SQLi

A resposta não mostra diferença de conteúdo, mas há diferença de tempo.

Sinais:

- atraso controlado em laboratório;
- variação reproduzível;
- comparação com baseline;
- cuidado com latência de rede.

### 5. Out-of-band SQLi

A confirmação ocorre por canal externo, como DNS ou HTTP, em laboratório preparado.

Requer:

- função suportada pelo SGBD;
- rede permitindo saída;
- infraestrutura controlada;
- autorização explícita.

### 6. Second-order SQLi

O payload não executa no momento em que é enviado. Ele é armazenado e usado depois em outro fluxo.

Exemplo conceitual:

1. usuário altera nome de perfil;
2. nome é salvo no banco;
3. painel administrativo usa esse nome em uma query dinâmica;
4. a falha aparece apenas no painel.

Sinais:

- entrada persistida;
- execução posterior;
- rota diferente;
- usuário diferente visualizando o dado.

## Como testar com segurança em laboratório

### Etapa 1: confirmar se o parâmetro influencia a resposta

Compare:

```text
id=1
id=2
id=abc
```

Observe:

- status HTTP;
- tamanho da resposta;
- conteúdo;
- tempo;
- mensagens de erro;
- logs.

### Etapa 2: testar delimitador

Use sondas simples em laboratório, como:

```text
<quote>
<quote><quote>
```

Objetivo:

- descobrir se o input alcança o parser SQL;
- não extrair dados;
- não alterar estado;
- observar erro ou comportamento diferente.

### Etapa 3: comparar condições

Use o conceito de condição verdadeira e falsa, sem focar em payload específico:

```text
<condicao_verdadeira>
<condicao_falsa>
```

Evidência esperada:

- duas respostas diferentes de forma previsível.

### Etapa 4: validar correção

Depois da mitigação:

- a query continua funcionando para entradas válidas;
- delimitadores são tratados como dados;
- não há erro SQL exposto;
- logs não mostram query alterada;
- testes booleanos deixam de alterar lógica;
- o usuário do banco não possui privilégios excessivos.

## Parametrização não resolve tudo

Prepared statements protegem valores, mas não resolvem automaticamente:

- nomes de coluna dinâmicos;
- nomes de tabela dinâmicos;
- direções de ordenação;
- cláusulas inteiras montadas dinamicamente;
- lógica de autorização quebrada;
- permissões excessivas no banco;
- stored procedures inseguras;
- NoSQL/ORM injection em outros contextos.

## Sinais de falso positivo

Nem todo erro com aspas é SQLi.

Pode ser:

- validação de input;
- erro do parser da aplicação;
- problema de serialização JSON;
- WAF;
- erro de template;
- erro de roteamento;
- exceção de ORM sem execução SQL;
- diferença de cache.

Por isso, busque evidência adicional.

## Relações com outras notas

- [[04 - SQL Injection - Avancado]]
- [[05 - NoSQL e ORM Injection]]
- [[09 - Checklist de Testes Autorizados]]
- [[10 - Templates de Relatorio e Nota Tecnica]]
