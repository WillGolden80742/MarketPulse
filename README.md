# MarketPulse

> **Motor de dados AI-Driven** — A IA decide o schema, gera scripts e cria skills reutilizáveis.

![Stack](https://img.shields.io/badge/Stack-Ruby%203.2%2B%20%7C%20Rails%207.1%20%7C%20SQLite%20%7C%20Sidekiq-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Visão Geral

MarketPulse é um sistema universal de importação e gerenciamento de dados onde **a inteligência artificial decide** a estrutura dos dados. Ele aceita qualquer formato (JSON, CSV, HTML, texto) e a IA automaticamente:

1. **Analisa** o conteúdo do arquivo
2. **Decide** quais são as colunas (nomes, tipos, descrições)
3. **Gera** scripts de extração em Ruby
4. **Cria** skills reutilizáveis para importações futuras
5. **Expõe** uma API RESTful dinâmica

```
Arquivo qualquer (JSON/CSV/HTML/Texto)
  ↓
[IA lê o conteúdo]
  ↓
[IA decide] → Quais são as colunas? Qual o tipo? Qual o nome?
  ↓
[IA gera script] → Código Ruby para extrair esses dados
  ↓
[Script virou Skill] → Reutilizável para próximas importações
  ↓
[Dados normalizados] → API consultável
```

---

## Características

- **AI-Driven Schema Detection** — A IA decide a estrutura, não heurísticas fixas
- **Processamento por Chunks** — Arquivos grandes divididos em pedacos processáveis
- **Skills Reutilizáveis** — Scripts gerados viram skills para reuso futuro
- **API RESTful Dinâmica** — Endpoints criados automaticamente para cada schema
- **Interface Estilo Excel** — Visualização familiar com MDI Icons
- **Enriquecimento de Dados** — Busca automática de informações complementares
- **Chat IA Integrado** — Assistente para consulta dos dados

---

## Stack Tecnológica

| Componente | Tecnologia |
|------------|------------|
| **Framework** | Ruby on Rails 7.1 |
| **Banco de Dados** | SQLite |
| **Background Jobs** | Sidekiq |
| **IA/LLM** | OpenRouter (mimo-v2.5) |
| **Ruby** | 3.2+ |

---

## Estrutura do Projeto

```
MarketPulse/
├── app/
│   ├── models/           # ActiveRecord models
│   │   ├── schema.rb     # Estrutura de dados importados
│   │   ├── datum.rb      # Registros genéricos
│   │   ├── skill.rb      # Skills auto-geradas
│   │   ├── import_job.rb # Jobs de importação
│   │   └── enrichment_cache.rb
│   ├── controllers/      # Controllers Rails
│   ├── services/         # Lógica de negócio
│   │   ├── ai_schema_service.rb      # IA decide schema
│   │   ├── ai_script_generator.rb    # IA gera scripts
│   │   ├── chunk_processor.rb        # Processamento por chunks
│   │   ├── file_parser_service.rb    # Parsers por formato
│   │   ├── enricher_service.rb       # Enriquecimento
│   │   ├── scraper_chain_service.rb  # Cadeia de scraping
│   │   └── chat_ai_service.rb        # Chat IA
│   └── jobs/             # Background jobs
├── db/
│   └── migrate/          # Migrações SQLite
├── lib/
│   └── ai/               # Módulos de IA
├── docs/                 # Documentação completa
└── config/               # Configurações Rails
```

---

## Models Principais

### Schema
Detecta e armazena a estrutura de dados importados.
```ruby
class Schema < ApplicationRecord
  has_many :data, dependent: :destroy
  serialize :colunas, JSON
end
```

### Datum
Registro genérico — funciona para QUALQUER dado importado.
```ruby
class Datum < ApplicationRecord
  belongs_to :schema
  serialize :data, JSON
  
  # Filtros dinâmicos
  scope :com_filtro, ->(coluna, operador, valor) { ... }
end
```

### Skill
Skills auto-geradas a partir de importações.
```ruby
class Skill < ApplicationRecord
  validates :name, presence: true, uniqueness: true
end
```

---

## API RESTful

### Base URL
```
http://localhost:3000
```

### Endpoints Principais

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/schemas` | Lista schemas |
| `GET` | `/schemas/:id` | Mostra schema |
| `GET` | `/schemas/:id/data` | Lista dados |
| `POST` | `/schemas/:id/data` | Cria registro |
| `POST` | `/imports` | Importa arquivo |
| `POST` | `/schema/analyze` | IA analisa arquivo |
| `GET` | `/skills` | Lista skills |
| `POST` | `/chat` | Chat IA |

### Filtros Dinâmicos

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

## Como Funciona

### 1. Importação de Dados

```bash
# Upload de arquivo
POST /imports
Content-Type: multipart/form-data

file: produtos.csv
```

### 2. IA Analisa o Schema

```bash
# IA detecta estrutura
POST /schema/analyze
Content-Type: multipart/form-data

file: produtos.csv

# Resposta
{
  "schema": {
    "colunas": [
      {"nome_normalizado": "codigo", "tipo_detectado": "codigo"},
      {"nome_normalizado": "produto", "tipo_detectado": "texto"},
      {"nome_normalizado": "preco", "tipo_detectado": "moeda"}
    ],
    "confianca": 0.85
  }
}
```

### 3. Script Gerado

A IA gera automaticamente o código Ruby para extração:

```ruby
class CsvProdutosExtractor
  def self.extract(file)
    CSV.foreach(file, headers: true, col_sep: ';').map do |row|
      {
        codigo: row['Cod'],
        produto: row['Prod'],
        preco: row['Val'].to_f,
        estoque: row['Qtd'].to_i
      }
    end
  end
end
```

### 4. Skill Criada

O script vira uma skill reutilizável para próximas importações do mesmo formato.

---

## Configuração

### Variáveis de Ambiente

```bash
# Configuração do banco
DATABASE_URL=sqlite3:db/development.sqlite3

# Configuração da IA (OpenRouter)
OPENROUTER_API_KEY=sua_chave_aqui

# Sidekiq
REDIS_URL=redis://localhost:6379
```

### Instalação

```bash
# Clonar repositório
git clone https://github.com/WillGolden80742/MarketPulse.git
cd MarketPulse

# Instalar dependências
bundle install

# Criar banco de dados
rails db:create
rails db:migrate

# Iniciar servidor
rails server

# Iniciar Sidekiq (background jobs)
bundle exec sidekiq
```

---

## Documentação

A documentação completa está na pasta `docs/`:

| Arquivo | Conteúdo |
|---------|----------|
| `00-VISAO-GERAL.md` | Visão geral do projeto |
| `02-MODELS.md` | Models ActiveRecord |
| `03-CONTROLLERS.md` | Controllers Rails |
| `05-AI-DRIVEN.md` | IA decide schema |
| `06-CHUNKS.md` | Processamento por chunks |
| `09-SERVICES.md` | Service objects |
| `12-DATABASE.md` | Migrações SQLite |
| `13-API.md` | Documentação da API |

---

## Licença

MIT License - veja [LICENSE](LICENSE) para detalhes.

---

**Desenvolvido por** [WillGolden80742](https://github.com/WillGolden80742)
