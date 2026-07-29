# Testes Automatizados

> RSpec + CI/CD — testes para verificar avancos e regressoes.

---

## Stack de Testes

| Ferramenta | Uso |
|------------|-----|
| **RSpec** | Framework de testes |
| **FactoryBot** | Criar dados de teste |
| **Faker** | Dados aleatorios |
| **SimpleCov** | Cobertura de codigo |
| **GitHub Actions** | CI automatico |

---

## Estrutura de Testes

```
spec/
├── models/
│   ├── schema_spec.rb
│   ├── datum_spec.rb
│   ├── skill_spec.rb
│   ├── extraction_script_spec.rb
│   ├── import_job_spec.rb
│   └── enrichment_cache_spec.rb
├── controllers/
│   ├── schemas_controller_spec.rb
│   ├── data_controller_spec.rb
│   ├── imports_controller_spec.rb
│   ├── scripts_controller_spec.rb
│   ├── skills_controller_spec.rb
│   └── chats_controller_spec.rb
├── services/
│   ├── ai_schema_service_spec.rb
│   ├── ai_script_generator_spec.rb
│   ├── chunk_processor_spec.rb
│   ├── file_parser_service_spec.rb
│   └── enricher_service_spec.rb
├── lib/
│   ├── parsers/
│   │   ├── csv_parser_spec.rb
│   │   ├── json_parser_spec.rb
│   │   ├── html_parser_spec.rb
│   │   └── text_parser_spec.rb
│   └── ai/
│       ├── schema_analyzer_spec.rb
│       └── chunk_splitter_spec.rb
├── factories/
│   ├── schemas.rb
│   ├── data.rb
│   ├── skills.rb
│   └── extraction_scripts.rb
├── support/
│   ├── database_cleaner.rb
│   └── helpers.rb
├── rails_helper.rb
└── spec_helper.rb
```

---

## Configuracao

### Gemfile (testes)

```ruby
group :test do
  gem 'rspec-rails'
  gem 'factory_bot_rails'
  gem 'faker'
  gem 'simplecov', require: false
  gem 'webmock'
  gem 'vcr'
end
```

### rails_helper.rb

```ruby
require 'spec_helper'
ENV['RAILS_ENV'] ||= 'test'
require_relative '../config/environment'

abort("The Rails environment is running in production mode!") if Rails.env.production?

require 'rspec/rails'
require 'simplecov'

SimpleCov.start 'rails' do
  add_filter '/spec/'
  add_filter '/config/'
  add_filter '/vendor/'
end

begin
  ActiveRecord::Migration.maintain_test_schema!
rescue ActiveRecord::PendingMigrationError => e
  abort e.to_s.strip
end

RSpec.configure do |config|
  config.fixture_paths = [Rails.root.join('spec/fixtures')]
  config.use_transactional_fixtures = true
  config.infer_spec_type_from_file_location!
  config.filter_rails_from_backtrace!
  
  # FactoryBot
  config.include FactoryBot::Syntax::Methods
  
  # Limpa banco entre testes
  config.before(:suite) do
    DatabaseCleaner.strategy = :transaction
    DatabaseCleaner.clean_with(:truncation)
  end
end
```

---

## Exemplos de Testes

### Model: Schema

```ruby
# spec/models/schema_spec.rb
require 'rails_helper'

RSpec.describe Schema, type: :model do
  describe 'validacoes' do
    it 'e valido com atributos validos' do
      schema = build(:schema)
      expect(schema).to be_valid
    end
    
    it 'e invalido sem arquivo_origem' do
      schema = build(:schema, arquivo_origem: nil)
      expect(schema).not_to be_valid
      expect(schema.errors[:arquivo_origem]).to include('não pode ficar em branco')
    end
    
    it 'e invalido com formato invalido' do
      schema = build(:schema, formato: 'invalido')
      expect(schema).not_to be_valid
    end
  end
  
  describe 'associacoes' do
    it 'tem muitos data' do
      schema = create(:schema)
      create_list(:datum, 3, schema: schema)
      expect(schema.data.count).to eq(3)
    end
    
    it 'destrui dados ao destruir schema' do
      schema = create(:schema)
      create_list(:datum, 3, schema: schema)
      expect { schema.destroy }.to change(Datum, :count).by(-3)
    end
  end
  
  describe '#colunas_nomes' do
    it 'retorna nomes normalizados' do
      schema = create(:schema, colunas: [
        { 'nome_original' => 'Codigo', 'nome_normalizado' => 'codigo' },
        { 'nome_original' => 'Produto', 'nome_normalizado' => 'produto' }
      ])
      expect(schema.colunas_nomes).to eq(['codigo', 'produto'])
    end
  end
end
```

### Model: Datum

```ruby
# spec/models/datum_spec.rb
require 'rails_helper'

RSpec.describe Datum, type: :model do
  describe 'validacoes' do
    it 'e valido com dados validos' do
      datum = build(:datum)
      expect(datum).to be_valid
    end
    
    it 'e invalido sem data' do
      datum = build(:datum, data: nil)
      expect(datum).not_to be_valid
    end
  end
  
  describe '.filtros' do
    before do
      @schema = create(:schema)
      create(:datum, schema: @schema, data: { 'preco' => 50, 'estoque' => 10 })
      create(:datum, schema: @schema, data: { 'preco' => 150, 'estoque' => 0 })
      create(:datum, schema: @schema, data: { 'preco' => 200, 'estoque' => 5 })
    end
    
    it 'filtra por preco maior que' do
      records = Datum.filtros(@schema.id, { 'preco>' => '100' })
      expect(records.count).to eq(2)
    end
    
    it 'filtra por estoque igual a zero' do
      records = Datum.filtros(@schema.id, { 'estoque' => '0' })
      expect(records.count).to eq(1)
    end
    
    it ' ordena por preco' do
      records = Datum.filtros(@schema.id, { 'sort' => 'preco', 'order' => 'desc' })
      precos = records.map { |r| r['preco'] }
      expect(precos).to eq([200, 150, 50])
    end
  end
  
  describe '.estatisticas_coluna' do
    before do
      @schema = create(:schema)
      create(:datum, schema: @schema, data: { 'preco' => 100 })
      create(:datum, schema: @schema, data: { 'preco' => 200 })
      create(:datum, schema: @schema, data: { 'preco' => 300 })
    end
    
    it 'retorna estatisticas corretas' do
      stats = Datum.estatisticas_coluna(@schema.id, 'preco')
      expect(stats[:min]).to eq(100)
      expect(stats[:max]).to eq(300)
      expect(stats[:media]).to eq(200)
    end
  end
end
```

### Controller: DataController

```ruby
# spec/controllers/data_controller_spec.rb
require 'rails_helper'

RSpec.describe DataController, type: :controller do
  let(:schema) { create(:schema) }
  
  describe 'GET #index' do
    before do
      create_list(:datum, 3, schema: schema)
      get :index, params: { schema_id: schema.id }
    end
    
    it 'retorna sucesso' do
      expect(response).to have_http_status(:ok)
    end
    
    it 'retorna os registros' do
      json = JSON.parse(response.body)
      expect(json.length).to eq(3)
    end
  end
  
  describe 'POST #create' do
    let(:valid_params) do
      {
        schema_id: schema.id,
        data: { 'codigo' => '9999', 'produto' => 'Teste', 'preco' => 50 }
      }
    end
    
    it 'cria um novo registro' do
      expect {
        post :create, params: valid_params
      }.to change(Datum, :count).by(1)
    end
    
    it 'retorna created' do
      post :create, params: valid_params
      expect(response).to have_http_status(:created)
    end
  end
  
  describe 'GET #stats' do
    before do
      create_list(:datum, 5, schema: schema)
      get :stats, params: { id: schema.id }
    end
    
    it 'retorna estatisticas' do
      json = JSON.parse(response.body)
      expect(json['total']).to eq(5)
    end
  end
end
```

### Service: AiSchemaService

```ruby
# spec/services/ai_schema_service_spec.rb
require 'rails_helper'

RSpec.describe AiSchemaService do
  describe '.analyze' do
    let(:file) { fixture_file_upload('produtos.csv', 'text/csv') }
    
    before do
      # Mock da LLM
      allow(LlmService).to receive(:chat).and_return({
        'colunas' => [
          { 'nome_normalizado' => 'codigo', 'tipo_detectado' => 'texto' },
          { 'nome_normalizado' => 'produto', 'tipo_detectado' => 'texto' },
          { 'nome_normalizado' => 'preco', 'tipo_detectado' => 'moeda' }
        ],
        'total_estimado' => 10,
        'confianca' => 0.9
      }.to_json)
    end
    
    it 'cria um schema' do
      expect {
        described_class.analyze(file)
      }.to change(Schema, :count).by(1)
    end
    
    it 'cria um extraction_script' do
      expect {
        described_class.analyze(file)
      }.to change(ExtractionScript, :count).by(1)
    end
    
    it 'cria uma skill' do
      expect {
        described_class.analyze(file)
      }.to change(Skill, :count).by(1)
    end
  end
end
```

### Parser: CsvParser

```ruby
# spec/lib/parsers/csv_parser_spec.rb
require 'rails_helper'

RSpec.describe CsvParser do
  describe '.parse' do
    it 'parseia CSV com ponto e virgula' do
      csv = "\"Codigo\";\"Produto\";\"Preco\"\n\"001\";\"Mouse\";\"25,90\""
      result = described_class.parse(csv)
      
      expect(result.length).to eq(1)
      expect(result.first['codigo']).to eq('001')
      expect(result.first['preco']).to eq(25.9)
    end
    
    it 'parseia CSV com virgula' do
      csv = "code,name,price\n001,Mouse,25.90"
      result = described_class.parse(csv)
      
      expect(result.length).to eq(1)
      expect(result.first['price']).to eq(25.9)
    end
  end
end
```

---

## Factories

```ruby
# spec/factories/schemas.rb
FactoryBot.define do
  factory :schema do
    arquivo_origem { Faker::File.file_name }
    formato { 'csv' }
    colunas do
      [
        { 'nome_original' => 'Codigo', 'nome_normalizado' => 'codigo', 'tipo_detectado' => 'texto' },
        { 'nome_original' => 'Produto', 'nome_normalizado' => 'produto', 'tipo_detectado' => 'texto' },
        { 'nome_original' => 'Preco', 'nome_normalizado' => 'preco', 'tipo_detectado' => 'moeda' }
      ]
    end
    total_registros { 0 }
    confianca { 0.9 }
  end
end

# spec/factories/data.rb
FactoryBot.define do
  factory :datum do
    association :schema
    data do
      {
        'codigo' => Faker::Number.number(digits: 4).to_s,
        'produto' => Faker::Commerce.product_name,
        'preco' => Faker::Commerce.price(range: 10..500),
        'estoque' => Faker::Number.number(digits: 2)
      }
    end
  end
end

# spec/factories/skills.rb
FactoryBot.define do
  factory :skill do
    name { "import-csv-#{Faker::Lorem.word}" }
    description { Faker::Lorem.sentence }
    triggers { 'csv, produtos' }
    content { '# Script de extracao' }
  end
end
```

---

## Rodar Testes

```bash
# Todos os testes
bundle exec rspec

# Com cobertura
COVERAGE=true bundle exec rspec

# Arquivo especifico
bundle exec rspec spec/models/datum_spec.rb

# Tag especifica
bundle exec rspec --tag focus

# Formato documentacao
bundle exec rspec --format documentation
```

---

## GitHub Actions (.github/workflows/test.yml)

```yaml
name: Testes

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: marketpulse_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.2'
          bundler-cache: true
      
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: |
          bundle install
          yarn install
      
      - name: Setup database
        run: |
          cp config/database.yml.ci config/database.yml
          bundle exec rails db:create db:schema:load
        env:
          RAILS_ENV: test
          DATABASE_URL: postgres://postgres:postgres@localhost:5432/marketpulse_test
      
      - name: Run tests
        run: bundle exec rspec
        env:
          RAILS_ENV: test
      
      - name: Upload coverage
        uses: actions/upload-artifact@v3
        with:
          name: coverage
          path: coverage/
```
