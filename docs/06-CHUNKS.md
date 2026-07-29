# Chunks — Processamento de Arquivos Grandes

> Arquivos grandes sao divididos em pedacos para a IA analisar.

---

## Conceito

Arquivos com milhares de linhas nao podem ser enviados inteiros para a IA. O sistema:

1. **Divide** o arquivo em chunks (pedacos)
2. **IA analisa** cada chunk separadamente
3. **Consolida** os resultados
4. **Gera** schema unico final

---

## Quando usar Chunks

| Tamanho | Acao |
|---------|------|
| < 50KB | IA analisa tudo de uma vez |
| 50KB - 500KB | Divide em chunks de 30 linhas |
| 500KB - 5MB | Divide em chunks de 20 linhas |
| > 5MB | Divide em chunks de 10 linhas + processamento em background |

---

## lib/ai/chunk_splitter.rb

```ruby
class ChunkSplitter
  DEFAULT_SIZE = 30
  
  def self.split(file_or_content, size: DEFAULT_SIZE)
    content = if file_or_content.respond_to?(:read)
      file_or_content.read
    else
      file_or_content
    end
    
    linhas = content.lines
    chunks = []
    
    linhas.each_slice(size) do |pedaco|
      chunks << pedaco.join
    end
    
    chunks
  end
  
  # Para CSV, preserva cabecalho em todos os chunks
  def self.split_csv(file_or_content, size: DEFAULT_SIZE)
    content = if file_or_content.respond_to?(:read)
      file_or_content.read
    else
      file_or_content
    end
    
    linhas = content.lines
    cabecalho = linhas.first
    dados = linhas[1..]
    
    chunks = []
    dados.each_slice(size) do |pedaco|
      chunks << ([cabecalho] + pedaco).join
    end
    
    chunks
  end
  
  # Para HTML, preserva <table> em todos os chunks
  def self.split_html(file_or_content, size: DEFAULT_SIZE)
    content = if file_or_content.respond_to?(:read)
      file_or_content.read
    else
      file_or_content
    end
    
    doc = Nokogiri::HTML(content)
    tabelas = doc.css('table')
    
    chunks = []
    tabelas.each do |tabela|
      linhas = tabela.css('tr')
      cabecalho = linhas.first
      
      linhas[1..].each_slice(size) do |pedaco|
        nova_tabela = Nokogiri::XML::Node.new('table', doc)
        nova_tabela << cabecalho.clone
        pedaco.each { |l| nova_tabela << l.clone }
        chunks << nova_tabela.to_html
      end
    end
    
    chunks
  end
end
```

---

## Consolidacao de Schemas

```ruby
class AiSchemaAnalyzer
  def self.merge_schemas(schemas)
    # Conta ocorrencias de cada coluna
    colunas_contagem = {}
    
    schemas.each do |schema|
      schema['colunas'].each do |col|
        nome = col['nome_normalizado']
        colunas_contagem[nome] ||= { coluna: col, count: 0 }
        colunas_contagem[nome][:count] += 1
      end
    end
    
    # Colunas que aparecem em mais de 50% dos chunks
    min_ocorrencias = schemas.size * 0.5
    colunas_finais = colunas_contagem.values
      .select { |c| c[:count] >= min_ocorrencias }
      .map { |c| c[:coluna] }
    
    {
      'colunas' => colunas_finais,
      'total_estimado' => schemas.first['total_estimado'] * schemas.size,
      'confianca' => calcular_confianca(colunas_contagem, schemas.size)
    }
  end
end
```

---

## Processamento em Background

Para arquivos muito grandes, o processamento roda em Sidekiq:

```ruby
# app/jobs/chunk_process_job.rb
class ChunkProcessJob < ApplicationJob
  queue_as :default
  
  def perform(import_job_id, file_path)
    job = ImportJob.find(import_job_id)
    
    # Divide em chunks
    chunks = ChunkSplitter.split(File.read(file_path))
    
    # Processa cada chunk
    schemas = []
    chunks.each_with_index do |chunk, i|
      schema = AiSchemaAnalyzer.analyze(chunk, job.formato)
      schemas << schema
      
      # Atualiza progresso
      job.update!(processados: i + 1, total: chunks.size)
    end
    
    # Consolida
    schema_final = AiSchemaAnalyzer.merge_schemas(schemas)
    
    # Salva
    Schema.create!(
      arquivo_origem: job.arquivo,
      formato: job.formato,
      colunas: schema_final['colunas'],
      total_registros: schema_final['total_estimado'],
      confianca: schema_final['confianca']
    )
    
    job.update!(status: :done)
  end
end
```

---

## Exemplo Visual

### Arquivo grande (1000 linhas):

```
Linha 1:  [cabecalho]
Linha 2:  [dado]
Linha 3:  [dado]
...
Linha 1001: [dado]
```

### Dividido em chunks de 30:

```
Chunk 1: linhas 1-30   → IA analisa → schema_1
Chunk 2: linhas 31-60  → IA analisa → schema_2
Chunk 3: linhas 61-90  → IA analisa → schema_3
...
Chunk 34: linhas 991-1001 → IA analisa → schema_34
```

### Consolidado:

```
schemas = [schema_1, schema_2, ..., schema_34]
schema_final = merge_schemas(schemas)
→ Schema unico com colunas que aparecem em >50% dos chunks
```
