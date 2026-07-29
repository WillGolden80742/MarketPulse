# API — Documentacao Completa

> Todos os endpoints, parametros e formatos de resposta.

---

## Base URL

```
http://localhost:3000
```

---

## Schemas

| Metodo | Rota | Descricao |
|--------|------|-----------|
| GET | `/schemas` | Lista schemas |
| GET | `/schemas/:id` | Mostra schema |
| DELETE | `/schemas/:id` | Remove schema |

---

## Dados

| Metodo | Rota | Descricao |
|--------|------|-----------|
| GET | `/schemas/:schema_id/data` | Lista dados |
| GET | `/schemas/:schema_id/data/:id` | Mostra registro |
| POST | `/schemas/:schema_id/data` | Cria registro |
| PUT | `/schemas/:schema_id/data/:id` | Atualiza registro |
| DELETE | `/schemas/:schema_id/data/:id` | Remove registro |
| GET | `/schemas/:schema_id/stats` | Estatisticas |

### Filtros

```
?preco>100          # Maior que
?estoque=0          # Igual a
?produto_like=mouse # Busca parcial
?sort=preco         # Ordenar
?order=desc         # Descendente
?limit=10           # Limite
?q=termo            # Busca em texto
```

---

## Importacao

| Metodo | Rota | Descricao |
|--------|------|-----------|
| POST | `/imports` | Importa arquivo |
| POST | `/imports/preview` | Preview antes de importar |

---

## Scripts

| Metodo | Rota | Descricao |
|--------|------|-----------|
| GET | `/scripts` | Lista scripts |
| GET | `/scripts/:id` | Mostra script |
| POST | `/scripts` | Cria script |
| POST | `/scripts/:id/execute` | Executa script |

---

## Skills

| Metodo | Rota | Descricao |
|--------|------|-----------|
| GET | `/skills` | Lista skills |
| GET | `/skills/search?q=X` | Busca skills |
| POST | `/skills` | Cria skill |
| PUT | `/skills/:id` | Atualiza skill |
| DELETE | `/skills/:id` | Remove skill |

---

## Enriquecimento

| Metodo | Rota | Descricao |
|--------|------|-----------|
| POST | `/schemas/:id/enrich` | Enriquece dados |
| GET | `/enrichments/status/:job_id` | Status |

---

## Chat

| Metodo | Rota | Descricao |
|--------|------|-----------|
| POST | `/chat` | Chat IA |

---

## Config

| Metodo | Rota | Descricao |
|--------|------|-----------|
| GET | `/config/providers` | Lista providers |
| POST | `/config/providers` | Atualiza provider |
| GET | `/config/serpapi` | Status SerpAPI |
| POST | `/config/serpapi` | Salva SerpAPI key |

---

## Formato de Resposta

```json
{
  "id": 1,
  "data": {
    "codigo": "4420",
    "produto": "Cabo Adapt",
    "preco": 8.16,
    "estoque": 4
  },
  "created_at": "2026-07-28T21:00:00Z"
}
```

## Erros

```json
{
  "error": "Mensagem de erro"
}
```
