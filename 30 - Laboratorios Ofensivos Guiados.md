---
tags: [laboratorio, ofensivo, sqli, drills]
status: em-estudo
---

# Laboratórios Ofensivos Guiados

## Estrutura de cada lab

Cada lab deve ter:

- objetivo;
- hipótese;
- ambiente;
- entrada testada;
- evidência esperada;
- evidência obtida;
- conclusão;
- mitigação;
- reteste.

## Lab 1 - Error-based em DVWA

Objetivo:

- confirmar SQLi por erro;
- entender contexto;
- comparar código vulnerável e corrigido.

Passos:

1. subir DVWA;
2. nível baixo;
3. enviar entrada válida;
4. enviar sonda de delimitador;
5. registrar erro;
6. subir nível;
7. comparar.

## Lab 2 - Blind SQLi

Objetivo:

- validar diferença booleana.

Passos:

1. escolher lab PortSwigger;
2. definir baseline;
3. testar verdadeiro/falso;
4. comparar resposta;
5. documentar.

## Lab 3 - Time-based

Objetivo:

- diferenciar latência de vulnerabilidade.

Passos:

1. medir baseline;
2. medir controle;
3. medir teste;
4. repetir;
5. calcular média.

## Lab 4 - ORDER BY

Objetivo:

- entender identificador dinâmico.

Crie endpoint:

```text
/products?sort=name&direction=asc
```

Versão insegura concatena valores.
Versão segura usa allow-list.

## Lab 5 - NoSQLi

Objetivo:

- comparar objeto vs string em MongoDB.

Passos:

1. endpoint inseguro com `req.body`;
2. enviar JSON normal;
3. enviar tipo objeto;
4. corrigir com schema;
5. retestar.

## Lab 6 - ORM raw query

Objetivo:

- comparar ORM seguro vs raw query concatenada.

## Lab 7 - Least privilege

Objetivo:

- medir impacto com usuário admin vs usuário mínimo.

## Lab 8 - CVE reading drill

Objetivo:

- ler advisory oficial;
- identificar versões afetadas;
- escrever nota técnica.

## Lab 9 - Relatório completo

Objetivo:

- transformar lab em achado profissional.

## Lab 10 - Pivot anti-loop

Regra:

> Se três testes não gerarem observável novo, registrar estagnação e pivotar.

## Relações

- [[08 - Laboratorio Pratico]]
- [[35 - Diario de Estudos Drills e Evolucao]]
