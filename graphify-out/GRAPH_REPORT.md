# Graph Report - Produtos  (2026-07-28)

## Corpus Check
- 16 files · ~105,547 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 172 nodes · 157 edges · 15 communities
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- 3. Endpoints da API
- MarketPulse — Documentacao Completa do Projeto
- 13. Pontos de Melhoria (Refatoracao)
- 2. Modelos de Dados
- 15. Notas de Implementacao
- 4. Scraper Multi-Fonte
- 5. Enriquecedor de Dados
- 14. Fluxo de Dados
- 6. Sistema de Skills
- 7. Configuracao Multi-Provider
- 8. Chat com IA
- Skills — Scripts Reutilizaveis
- AI-Driven — IA Decide o Schema
- Chunks — Processamento de Arquivos Grandes
- Scripts — Geracao e Execucao

## God Nodes (most connected - your core abstractions)
1. `API — Documentacao Completa` - 12 edges
2. `Skills — Scripts Reutilizaveis` - 10 edges
3. `Controllers — Orquestracao HTTP` - 9 edges
4. `Workflow Git/VSCode/GitHub` - 9 edges
5. `AI-Driven — IA Decide o Schema` - 8 edges
6. `Scripts — Geracao e Execucao` - 8 edges
7. `Services — Logica de Negocio` - 8 edges
8. `Database — Migracoes e Schema` - 8 edges
9. `Testes Automatizados` - 8 edges
10. `Models — ActiveRecord e Regras de Negocio` - 7 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities (15 total, 0 thin omitted)

### Community 0 - "3. Endpoints da API"
Cohesion: 0.09
Nodes (22): 1. Criar branch para feature, 1. Criar repositorio no GitHub, 2. Conectar VSCode ao repositorio, 2. Fazer alteracoes, 3. Configurar Git, 3. Stage e Commit, 4. Push para GitHub, 5. Criar Pull Request (+14 more)

### Community 1 - "MarketPulse — Documentacao Completa do Projeto"
Cohesion: 0.12
Nodes (15): Configuracao, Controller: DataController, Estrutura de Testes, Exemplos de Testes, Factories, Gemfile (testes), GitHub Actions (.github/workflows/test.yml), Model: Datum (+7 more)

### Community 2 - "13. Pontos de Melhoria (Refatoracao)"
Cohesion: 0.14
Nodes (13): API — Documentacao Completa, Base URL, Chat, Config, Dados, Enriquecimento, Erros, Filtros (+5 more)

### Community 3 - "2. Modelos de Dados"
Cohesion: 0.20
Nodes (9): AI-Driven (IA Decide), Core (Rails), Dados, Documentacao, MarketPulse — Documentacao Completa (Ruby on Rails), Principio Fundamental, Qualidade, Resumo dos Modulos (+1 more)

### Community 4 - "15. Notas de Implementacao"
Cohesion: 0.20
Nodes (9): Datum, EnrichmentCache, ImportJob, Models — ActiveRecord e Regras de Negocio, Principio, Schema, Skill, Tabela (+1 more)

### Community 5 - "4. Scraper Multi-Fonte"
Cohesion: 0.20
Nodes (9): ApplicationController, ChatsController, ConfigsController, Controllers — Orquestracao HTTP, DataController, EnrichmentsController, ImportsController, SchemasController (+1 more)

### Community 6 - "5. Enriquecedor de Dados"
Cohesion: 0.22
Nodes (8): AiSchemaService, AiScriptGenerator, ChatAiService, ChunkProcessor, EnricherService, FileParserService, Services — Logica de Negocio, Services Principais

### Community 7 - "14. Fluxo de Dados"
Cohesion: 0.22
Nodes (8): Estatisticas, Filtros Dinamicos, Formato das Respostas, Lista de dados, Lista de schemas, Mapa Completo, Rotas Principais, Routes — Mapa de Rotas

### Community 8 - "6. Sistema de Skills"
Cohesion: 0.22
Nodes (8): 001_create_schemas.rb, 002_create_data.rb, 003_create_skills.rb, 004_create_import_jobs.rb, 005_create_enrichment_caches.rb, 006_create_extraction_scripts.rb, Database — Migracoes e Schema, database.yml

### Community 9 - "7. Configuracao Multi-Provider"
Cohesion: 0.25
Nodes (7): Amazon Scraper, Chain Scraper, Kabum Scraper, lib/scrapers/, Mercado Livre Scraper, Scrapers — Cadeia de Busca Multi-Fonte, SerpAPI Scraper

### Community 10 - "8. Chat com IA"
Cohesion: 0.29
Nodes (6): CSV Parser, HTML Parser, JSON Parser, lib/parsers/, Parsers — Leitura de Arquivos, Text Parser

### Community 14 - "Skills — Scripts Reutilizaveis"
Cohesion: 0.14
Nodes (13): API, app/models/extraction_script.rb, app/models/skill.rb (atualizado), app/services/ai_script_generator.rb (atualizado), Beneficios, Cenario 1: Mesmo formato, Cenario 2: Formato parecido, Cenario 3: Formato novo (+5 more)

### Community 15 - "AI-Driven — IA Decide o Schema"
Cohesion: 0.17
Nodes (11): AI-Driven — IA Decide o Schema, API, Conceito, Entrada: CSV com cabecalhos ruins, Exemplo de Uso, Exemplo: IA cria coluna calculada, Fluxo, IA com Liberdade (+3 more)

### Community 16 - "Chunks — Processamento de Arquivos Grandes"
Cohesion: 0.18
Nodes (10): Arquivo grande (1000 linhas):, Chunks — Processamento de Arquivos Grandes, Conceito, Consolidacao de Schemas, Consolidado:, Dividido em chunks de 30:, Exemplo Visual, lib/ai/chunk_splitter.rb (+2 more)

### Community 17 - "Scripts — Geracao e Execucao"
Cohesion: 0.20
Nodes (9): API, Conceito, Execucao de Scripts, Exemplo de Script Gerado, Extracao de JSON Aninhado, Extracao de Scripts para HTML, IA gera para CSV de produtos:, lib/ai/script_generator.rb (+1 more)

## Knowledge Gaps
- **126 isolated node(s):** `Visao Geral`, `Principio Fundamental`, `Documentacao`, `AI-Driven (IA Decide)`, `Core (Rails)` (+121 more)
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What connects `Visao Geral`, `Principio Fundamental`, `Documentacao` to the rest of the system?**
  _126 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `3. Endpoints da API` be split into smaller, more focused modules?**
  _Cohesion score 0.08695652173913043 - nodes in this community are weakly interconnected._
- **Should `MarketPulse — Documentacao Completa do Projeto` be split into smaller, more focused modules?**
  _Cohesion score 0.125 - nodes in this community are weakly interconnected._
- **Should `13. Pontos de Melhoria (Refatoracao)` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Should `Skills — Scripts Reutilizaveis` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._