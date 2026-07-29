# Graph Report - Produtos  (2026-07-28)

## Corpus Check
- 17 files · ~108,164 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 199 nodes · 183 edges · 18 communities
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
- 9. Sandbox de Arquivos
- Dados
- Skills
- Skills — Scripts Reutilizaveis
- AI-Driven — IA Decide o Schema
- Chunks — Processamento de Arquivos Grandes
- Scripts — Geracao e Execucao

## God Nodes (most connected - your core abstractions)
1. `Skills — Scripts Reutilizaveis` - 10 edges
2. `API — Documentacao Completa` - 10 edges
3. `Controllers — Orquestracao HTTP` - 9 edges
4. `Database — Migracoes e Schema` - 9 edges
5. `Exemplos de Uso` - 9 edges
6. `AI-Driven — IA Decide o Schema` - 8 edges
7. `Scripts — Geracao e Execucao` - 8 edges
8. `Models — ActiveRecord e Regras de Negocio` - 7 edges
9. `Services — Logica de Negocio` - 7 edges
10. `Chunks — Processamento de Arquivos Grandes` - 7 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities (18 total, 0 thin omitted)

### Community 0 - "3. Endpoints da API"
Cohesion: 0.10
Nodes (20): 1. Importar JSON, 2. Importar CSV, 3. Importar HTML, 4. Importar Texto, 5. Enriquecer Dados, 6. Usar Chat IA, 7. CRUD de Dados, 8. Exportar Dados (+12 more)

### Community 1 - "MarketPulse — Documentacao Completa do Projeto"
Cohesion: 0.10
Nodes (19): API — Documentacao Completa, Base URL, Chat, Com acao, Config, Deletar schema, Enriquecer por lote, Enriquecimento (+11 more)

### Community 2 - "13. Pontos de Melhoria (Refatoracao)"
Cohesion: 0.12
Nodes (16): Comandos Para Comecar, Componentes de UI, CSS do Tema Excel, CSS dos Icones, Decisoes de Arquitetura, Design Inspirado no Excel, Estrutura Completa do Projeto, Icones Principais (+8 more)

### Community 3 - "2. Modelos de Dados"
Cohesion: 0.18
Nodes (10): 1. Convention over Configuration (CoC), 2. MVC — Separacao de Responsabilidades, 3. Fat Model, Skinny Controller, 4. RESTful Routes, Documentacao, Estrutura Rails, MarketPulse — Documentacao Completa (Ruby on Rails), Principio Fundamental (+2 more)

### Community 4 - "15. Notas de Implementacao"
Cohesion: 0.20
Nodes (9): Datum, EnrichmentCache, ImportJob, Models — ActiveRecord e Regras de Negocio, Principio, Schema, Skill, Tabela (+1 more)

### Community 5 - "4. Scraper Multi-Fonte"
Cohesion: 0.20
Nodes (9): ApplicationController, ChatsController, ConfigsController, Controllers — Orquestracao HTTP, DataController, EnrichmentsController, ImportsController, SchemasController (+1 more)

### Community 6 - "5. Enriquecedor de Dados"
Cohesion: 0.20
Nodes (9): Database — Migracoes e Schema, database.yml, Migracao 001: schemas, Migracao 002: data, Migracao 003: skills, Migracao 004: import_jobs, Migracao 005: enrichment_caches, schema.rb (+1 more)

### Community 7 - "14. Fluxo de Dados"
Cohesion: 0.22
Nodes (8): Estatisticas, Filtros Dinamicos, Formato das Respostas, Lista de dados, Lista de schemas, Mapa Completo, Rotas Principais, Routes — Mapa de Rotas

### Community 8 - "6. Sistema de Skills"
Cohesion: 0.25
Nodes (7): ActionParser e ActionExecutor, ChatAiService, EnricherService, FileParserService, Quando usar Service, SchemaDetectorService, Services — Logica de Negocio

### Community 9 - "7. Configuracao Multi-Provider"
Cohesion: 0.25
Nodes (7): Amazon Scraper, Chain Scraper (Cadeia de Fallback), Kabum Scraper, lib/scrapers/, Mercado Livre Scraper, Scrapers — Cadeia de Busca Multi-Fonte, SerpAPI Scraper

### Community 10 - "8. Chat com IA"
Cohesion: 0.25
Nodes (7): Config Sidekiq, EnrichmentJob, Estrutura, ImportJob, Jobs — Background Processing, Uso, Workers (Sidekiq)

### Community 11 - "9. Sandbox de Arquivos"
Cohesion: 0.29
Nodes (6): CSV Parser, HTML Parser, JSON Parser, lib/parsers/, Parsers — Leitura de Arquivos, Text Parser

### Community 12 - "Dados"
Cohesion: 0.29
Nodes (7): Atualizar registro, Criar registro, Dados, Deletar registro, Estatisticas, Listar dados, Mostrar registro

### Community 13 - "Skills"
Cohesion: 0.33
Nodes (6): Atualizar skill, Buscar skills, Criar skill, Deletar skill, Listar skills, Skills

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
- **143 isolated node(s):** `Visao Geral`, `Principio Fundamental`, `Estrutura Rails`, `1. Convention over Configuration (CoC)`, `2. MVC — Separacao de Responsabilidades` (+138 more)
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `API — Documentacao Completa` connect `MarketPulse — Documentacao Completa do Projeto` to `Dados`, `Skills`?**
  _High betweenness centrality (0.023) - this node is a cross-community bridge._
- **Why does `Dados` connect `Dados` to `MarketPulse — Documentacao Completa do Projeto`?**
  _High betweenness centrality (0.009) - this node is a cross-community bridge._
- **What connects `Visao Geral`, `Principio Fundamental`, `Estrutura Rails` to the rest of the system?**
  _143 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `3. Endpoints da API` be split into smaller, more focused modules?**
  _Cohesion score 0.09523809523809523 - nodes in this community are weakly interconnected._
- **Should `MarketPulse — Documentacao Completa do Projeto` be split into smaller, more focused modules?**
  _Cohesion score 0.1 - nodes in this community are weakly interconnected._
- **Should `13. Pontos de Melhoria (Refatoracao)` be split into smaller, more focused modules?**
  _Cohesion score 0.11764705882352941 - nodes in this community are weakly interconnected._
- **Should `Skills — Scripts Reutilizaveis` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._