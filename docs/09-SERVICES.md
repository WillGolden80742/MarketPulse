# Services — Logica de Negocio

> Services ficam entre Controllers e Models. Logica complexa vai aqui.

---

## Services Principais

```
app/services/
├── ai_schema_service.rb          # IA decide schema
├── ai_script_generator.rb        # IA gera scripts
├── chunk_processor.rb            # Processamento por chunks
├── file_parser_service.rb        # Parsers por formato
├── enricher_service.rb           # Enriquecimento
├── scraper_chain_service.rb      # Cadeia de scraping
├── chat_ai_service.rb            # Chat IA
└── action_executor_service.rb    # Execucao de acoes
```

---

## AiSchemaService

```ruby
# app/services/ai_schema_service.rb
class AiSchemaService
  def self.analyze(file)
    # 1. Le conteudo
    conteudo = file.read
    file.rewind
    
    # 2. Detecta formato
    formato = FormatDetector.detect(conteudo)
    
    # 3. Divide em chunks se grande
    chunks = ChunkSplitter.split(conteudo, formato)
    
    # 4. IA analisa cada chunk
    schemas = chunks.map { |chunk| AiSchemaAnalyzer.analyze(chunk, formato) }
    
    # 5. Consolida schemas
    schema_final = AiSchemaAnalyzer.merge_schemas(schemas)
    
    # 6. Salva schema
    schema = Schema.create!(
      arquivo_origem: file.original_filename,
      formato: formato,
      colunas: schema_final['colunas'],
      total_registros: schema_final['total_estimado'],
      confianca: schema_final['confianca']
    )
    
    # 7. Gera script
    script = AiScriptGenerator.generate_and_save(schema)
    
    # 8. Salva skill
    skill = Skill.de_script(script[:extraction_script])
    
    { schema: schema, script: script, skill: skill }
  end
end
```

---

## AiScriptGenerator

```ruby
# app/services/ai_script_generator.rb
class AiScriptGenerator
  def self.generate_and_save(schema)
    # Gera script via LLM
    script_content = AiScriptGenerator.generate(schema)
    
    # Salva ExtractionScript
    extraction_script = ExtractionScript.create!(
      schema: schema,
      nome: "#{schema.formato}_#{schema.id}",
      script_content: script_content,
      formato: schema.formato,
      colunas_mapeadas: schema.colunas.map { |c|
        [c['nome_original'], c['nome_normalizado']]
      }.to_h
    )
    
    # Cria Skill
    skill = Skill.create!(
      name: "import-#{schema.formato}-#{schema.id}",
      description: "Script auto-gerado para #{schema.formato}",
      triggers: [schema.formato, *schema.colunas.map { |c| c['nome_normalizado'] }].join(', '),
      content: script_content
    )
    
    extraction_script.update!(skill: skill)
    
    { extraction_script: extraction_script, skill: skill }
  end
end
```

---

## ChunkProcessor

```ruby
# app/services/chunk_processor.rb
class ChunkProcessor
  def self.process(file, schema_id)
    schema = Schema.find(schema_id)
    chunks = ChunkSplitter.split(file.read, schema.formato)
    
    chunks.each_with_index do |chunk, i|
      # Parseia chunk
      records = FileParser.parse_string(chunk, schema.formato)
      
      # Salva registros
      records.each do |rec|
        Datum.create!(schema_id: schema_id, data: rec)
      end
      
      # Atualiza progresso
      yield(i + 1, chunks.size) if block_given?
    end
  end
end
```

---

## FileParserService

```ruby
# app/services/file_parser_service.rb
class FileParserService
  def self.parse(file, formato)
    conteudo = file.read
    file.rewind
    
    case formato
    when 'json'  then JsonParser.parse(conteudo)
    when 'csv'   then CsvParser.parse(conteudo)
    when 'html'  then HtmlParser.parse(conteudo)
    when 'text'  then TextParser.parse(conteudo)
    else []
    end
  end
  
  def self.parse_string(conteudo, formato)
    case formato
    when 'json'  then JsonParser.parse(conteudo)
    when 'csv'   then CsvParser.parse(conteudo)
    when 'html'  then HtmlParser.parse(conteudo)
    when 'text'  then TextParser.parse(conteudo)
    else []
    end
  end
end
```

---

## EnricherService

```ruby
# app/services/enricher_service.rb
class EnricherService
  def self.enrich(schema_id, campos: ['foto', 'descricao'])
    schema = Schema.find(schema_id)
    records = Datum.por_schema(schema_id)
    
    records.find_each do |record|
      campos.each do |campo|
        next if record[campo].present?
        
        valor = buscar_em_fontes(record)
        if valor
          record[campo] = valor
          record.save!
        end
      end
    end
  end
end
```

---

## ChatAiService

```ruby
# app/services/chat_ai_service.rb
class ChatAiService
  def self.chat(message, context, history = [])
    config = ConfigService.load
    provider = config[:providers]&.dig('opencode-go')
    
    return 'Provider nao configurado' unless provider&.dig(:enabled)
    
    api_key = provider[:apis]&.find { |a| a[:active] }&.dig(:key)
    
    response = HTTParty.post(
      'https://openrouter.ai/api/v1/chat/completions',
      headers: {
        'Content-Type' => 'application/json',
        'Authorization' => "Bearer #{api_key}"
      },
      body: {
        model: 'mimo-v2.5',
        messages: montar_mensagens(message, context, history),
        max_tokens: 1024,
        temperature: 0.7
      }.to_json
    )
    
    response.dig('choices', 0, 'message', 'content') || 'Erro ao processar'
  end
end
```
