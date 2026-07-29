# MarketPulse — Documentacao Completa (Ruby on Rails)

> **Stack:** Ruby 3.2+ / Rails 7.1 / SQLite / Sidekiq / LLM API  
> **Filosofia:** Rails Way + AI-Driven Schema Detection  
> **Objetivo:** Sistema universal onde a **IA decide** cabecalhos, gera scripts e cria skills reutilizaveis  
> **Design:** Inspirado no Excel + MDI Icons

---

## Visao Geral

MarketPulse e um **motor de dados AI-DRIVEN** que:

1. Aceita **qualquer formato** (JSON, CSV, HTML, texto)
2. A **IA DECIDE** os cabecalhos da tabela (nao fixa nada)
3. Para arquivos grandes, usa **CHUNKS** (pedacos processados separadamente)
4. A **IA GERA SCRIPTS** de extracao de dados
5. Os scripts viram **SKILLS reutilizaveis** para importacoes futuras
6. Expoe **API RESTful** dinamica
7. Tem **testes automatizados** para verificar avancos
8. Interface **estilo Excel** com **MDI Icons**

---

## Principio Fundamental

> **A IA e DONA do schema.** Ela le os dados, decide o que sao colunas, gera o script de extracao, e salva como skill.

```
Arquivo qualquer
  ↓
[IA le o conteudo]
  ↓
[IA decide] → Quais sao as colunas? Qual o tipo? Qual o nome?
  ↓
[IA gera script] → Codigo Ruby para extrair esses dados
  ↓
[Script virou Skill] → Reutilizavel para proximas importacoes
  ↓
[Dados normalizados] → API consultavel
```

---

## Documentacao

| # | Arquivo | Conteudo |
|---|---------|----------|
| 00 | `00-VISAO-GERAL.md` | Esta visao geral |
| 01 | `01-APLICACAO.md` | Estrutura da pasta app/ |
| 02 | `02-MODELS.md` | Models ActiveRecord |
| 03 | `03-CONTROLLERS.md` | Controllers Rails |
| 04 | `04-ROUTES.md` | Rotas RESTful |
| 05 | `05-AI-DRIVEN.md` | IA decide schema |
| 06 | `06-CHUNKS.md` | Processamento por chunks |
| 07 | `07-SCRIPTS.md` | Geracao de scripts |
| 08 | `08-SKILLS.md` | Skills reutilizaveis |
| 09 | `09-SERVICES.md` | Service objects |
| 10 | `10-PARSERS.md` | Parsers por formato |
| 11 | `11-SCRAPERS.md` | Cadeia de scraping |
| 12 | `12-DATABASE.md` | Migracoes SQLite |
| 13 | `13-API.md` | Documentacao da API |
| 14 | `14-TESTES.md` | Testes automatizados |
| 15 | `15-GIT-VSCODE.md` | Workflow Git/VSCode |
| 16 | `16-MELHORIAS.md` | Roadmap e design |

---

## Resumo dos Modulos

### AI-Driven (IA Decide)
- `05-AI-DRIVEN.md` — IA analisa e decide schema
- `06-CHUNKS.md` — Arquivos grandes divididos em pedacos
- `07-SCRIPTS.md` — IA gera scripts Ruby
- `08-SKILLS.md` — Scripts viram skills reutilizaveis

### Core (Rails)
- `01-APLICACAO.md` — Estrutura do projeto
- `02-MODELS.md` — ActiveRecord models
- `03-CONTROLLERS.md` — Controllers finos
- `04-ROUTES.md` — Rotas RESTful
- `09-SERVICES.md` — Logica complexa
- `12-DATABASE.md` — Migracoes

### Dados
- `10-PARSERS.md` — Leitura de arquivos
- `11-SCRAPERS.md` — Busca na web
- `13-API.md` — Endpoints

### Qualidade
- `14-TESTES.md` — RSpec + CI
- `15-GIT-VSCODE.md` — Versionamento
- `16-MELHORIAS.md` — Roadmap
