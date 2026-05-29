---
tags: [sqlmap, sqli, automacao, ofensivo]
status: em-estudo
---

# sqlmap com Critério em Escopo Autorizado

## Papel do sqlmap

sqlmap acelera validação quando já existe hipótese. Ele não substitui análise manual.

## Quando usar

- alvo em escopo;
- automação permitida;
- evidência manual inicial;
- endpoint não destrutivo;
- taxa controlada;
- request compreendido;
- critério de parada definido.

## Quando não usar

- sem autorização;
- sem evidência;
- endpoint sensível de escrita;
- produção sem janela;
- risco de lockout;
- necessidade de preservar dados;
- apenas curiosidade.

## Preparar request

Capture no Burp e salve como:

```text
request.txt
```

## Comando base seguro

```bash
sqlmap -r request.txt --batch --level=1 --risk=1 --threads=1
```

## Limitar parâmetro

```bash
sqlmap -r request.txt -p parametro_suspeito --batch --level=1 --risk=1 --threads=1
```

## Limitar técnica

```bash
sqlmap -r request.txt -p parametro_suspeito --technique=BE --batch --level=1 --risk=1
```

Técnicas:

- `B`: boolean-based;
- `E`: error-based;
- `U`: union;
- `S`: stacked queries;
- `T`: time-based;
- `Q`: inline.

Em ambientes sensíveis, evite técnicas de maior impacto sem autorização explícita.

## Controlar taxa

```bash
sqlmap -r request.txt -p parametro_suspeito --delay=1 --timeout=10 --retries=1 --threads=1 --batch
```

## Proxy pelo Burp

```bash
sqlmap -r request.txt -p parametro_suspeito --proxy=http://127.0.0.1:8080 --batch
```

## O que registrar

- comando;
- versão;
- request;
- parâmetro;
- técnicas;
- nível/risco;
- horário;
- saída relevante;
- limitação;
- conclusão.

## O que evitar por padrão

- dump completo;
- escrita de arquivo;
- shell;
- alteração de dados;
- enumeração massiva;
- execução de comando no sistema.

Pare quando houver evidência suficiente.

## Relações

- [[24 - Burp Suite para SQLi e Bancos]]
- [[29 - Playbooks de Evidencia para SQLi]]
