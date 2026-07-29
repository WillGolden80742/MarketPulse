# Routes — Mapa de Rotas

> config/routes.rb — Todas as rotas RESTful do MarketPulse.

---

## Rotas Principais

```ruby
# config/routes.rb
Rails.application.routes.draw do
  
  # Schemas (listar, ver, deletar)
  resources :schemas, only: [:index, :show, :destroy]
  
  # Dados (CRUD generico dentro de um schema)
  resources :schemas do
    resources :data, controller: 'data', only: [:index, :show, :create, :update, :destroy]
    get :stats, on: :member
    post :enrich, on: :member
  end
  
  # Importacao
  resources :imports, only: [:create] do
    post :preview, on: :collection
  end
  
  # Skills
  resources :skills, only: [:index, :show, :create, :update, :destroy] do
    get :search, on: :collection
    get :import_skills, on: :collection
    get :patterns, on: :collection
  end
  
  # Chat
  post '/chat', to: 'chats#create'
  
  # Config
  scope '/config' do
    get '/providers', to: 'configs#providers'
    post '/providers', to: 'configs#update_provider'
    get '/serpapi', to: 'configs#serpapi'
    post '/serpapi', to: 'configs#update_serpapi'
  end
  
  # Health check
  get '/health', to: proc { [200, {}, ['OK']] }
end
```

---

## Mapa Completo

| Metodo | Rota | Controller#Action | Descricao |
|--------|------|-------------------|-----------|
| GET | `/schemas` | schemas#index | Lista schemas |
| GET | `/schemas/:id` | schemas#show | Mostra schema |
| DELETE | `/schemas/:id` | schemas#destroy | Remove schema |
| GET | `/schemas/:id/data` | data#index | Lista dados do schema |
| GET | `/schemas/:id/data/:id` | data#show | Mostra registro |
| POST | `/schemas/:id/data` | data#create | Cria registro |
| PUT | `/schemas/:id/data/:id` | data#update | Atualiza registro |
| DELETE | `/schemas/:id/data/:id` | data#destroy | Remove registro |
| GET | `/schemas/:id/stats` | data#stats | Estatisticas |
| POST | `/schemas/:id/enrich` | enrichments#create | Enriquece dados |
| POST | `/imports` | imports#create | Importa arquivo |
| POST | `/imports/preview` | imports#preview | Preview importacao |
| GET | `/skills` | skills#index | Lista skills |
| GET | `/skills/search` | skills#search | Busca skills |
| GET | `/skills/:id` | skills#show | Mostra skill |
| POST | `/skills` | skills#create | Cria skill |
| PUT | `/skills/:id` | skills#update | Atualiza skill |
| DELETE | `/skills/:id` | skills#destroy | Remove skill |
| POST | `/chat` | chats#create | Chat IA |
| GET | `/config/providers` | configs#providers | Lista providers |
| POST | `/config/providers` | configs#update_provider | Atualiza provider |
| GET | `/config/serpapi` | configs#serpapi | Status SerpAPI |
| POST | `/config/serpapi` | configs#update_serpapi | Salva SerpAPI key |

---

## Filtros Dinamicos

Qualquer query param vira filtro:

```bash
# Filtrar por preco > 100
GET /schemas/1/data?preco>100

# Filtrar por estoque = 0
GET /schemas/1/data?estoque=0

# Busca em texto
GET /schemas/1/data?q=mouse+gamer

# Ordenar
GET /schemas/1/data?sort=preco&order=desc

# Paginacao
GET /schemas/1/data?limit=10&offset=20

# Filtrar por categoria (valores separados por virgula)
GET /schemas/1/data?categoria_in=Cabos,Energia

# Busca parcial
GET /schemas/1/data?produto_like=gamer
```

---

## Formato das Respostas

### Lista de schemas

```json
[
  {
    "id": 1,
    "arquivo": "produtos.csv",
    "formato": "csv",
    "colunas": [...],
    "total_registros": 669,
    "confianca": 0.95,
    "created_at": "2026-07-28T21:00:00Z"
  }
]
```

### Lista de dados

```json
[
  {
    "id": 1,
    "schema_id": 1,
    "data": {
      "codigo": "4420",
      "produto": "Cabo Adapt Conv 2x Molex",
      "preco": 8.16,
      "estoque": 4
    },
    "created_at": "2026-07-28T21:00:00Z",
    "updated_at": "2026-07-28T21:00:00Z"
  }
]
```

### Estatisticas

```json
{
  "total": 669,
  "colunas": {
    "preco": {
      "min": 1.79,
      "max": 4884.78,
      "media": 245.30,
      "mediana": 85.50,
      "soma": 164005.70,
      "count": 669
    },
    "categoria": {
      "valores_unicos": 27,
      "top_5": [
        ["Cabos", 89],
        ["Energia", 68],
        ["Teclado", 56],
        ["Mouse", 49],
        ["Conectividade", 42]
      ]
    }
  }
}
```
