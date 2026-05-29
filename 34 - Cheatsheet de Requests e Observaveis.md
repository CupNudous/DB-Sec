---
tags: [cheatsheet, requests, observaveis, sqli]
status: referencia
---

# Cheatsheet de Requests e Observáveis

## curl com status, tamanho e tempo

```bash
curl -s -o /tmp/resp.html -w "status=%{http_code} size=%{size_download} time=%{time_total}\n" "https://alvo-autorizado/endpoint?id=1"
```

## Comparar duas respostas

```bash
curl -s "https://alvo-autorizado/endpoint?id=1" -o base.html
curl -s "https://alvo-autorizado/endpoint?id=2" -o teste.html
diff -u base.html teste.html
```

## Salvar headers

```bash
curl -i "https://alvo-autorizado/endpoint?id=1" -o resposta_com_headers.txt
```

## Enviar JSON

```bash
curl -s -X POST "https://alvo-autorizado/api/search"   -H "Content-Type: application/json"   -d '{"q":"teste"}'   -o resp.json
```

## Medir várias vezes

```bash
for i in {1..5}; do
  curl -s -o /dev/null -w "$i status=%{http_code} size=%{size_download} time=%{time_total}\n" "https://alvo-autorizado/endpoint?id=1"
done
```

## Buscar erros

```bash
grep -Ei "sql|syntax|mysql|postgres|sqlite|oracle|odbc|jdbc|exception|stack|trace" resposta.html
```

## jq

```bash
cat resp.json | jq .
cat resp.json | jq 'keys'
cat resp.json | jq '.data | length'
```

## Observáveis

| Observável | Possível interpretação |
|---|---|
| 500 | erro interno |
| 400 | validação |
| 403 | WAF/autorização |
| tamanho muda | diferença lógica |
| tempo muda | possível time-based |
| erro SQL | forte evidência |
| erro ORM | query dinâmica |
| erro BSON | NoSQL/Mongo |
| redirect muda | sessão/auth |

## Campos interessantes

```text
id
user_id
tenant_id
q
search
query
filter
where
sort
order
order_by
direction
page
limit
offset
status
email
username
role
```

## Relações

- [[09 - Checklist de Testes Autorizados]]
- [[24 - Burp Suite para SQLi e Bancos]]
