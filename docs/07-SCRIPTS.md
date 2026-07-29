# Scripts — Geracao e Execucao

> A IA gera scripts Ruby para extrair dados de qualquer arquivo.

---

## Conceito

Apos analisar o arquivo, a IA **gera um script Ruby** que:

1. Le o arquivo
2. Extrai os dados
3. Normaliza
4. Salva no banco

O script e **reutilizavel** — se voce tiver outro arquivo do mesmo formato, o mesmo script funciona.

---

## lib/ai/script_generator.rb

```ruby
class AiScriptGenerator
  SYSTEM_PROMPT = <<~PROMPT
    Voce e um gerador de scripts Ruby. Baseado no schema abaixo, gere um script Ruby que:
    
    1. Leia o arquivo
    2. Extraia os dados
    3. Normalize (tipos, nomes)
    4. Retorne um array de hashes
    
    Schema:
    {schema_json}
    
    REGRAS:
    - Use apenas bibliotecas padrao (csv, json, nokogiri)
    - O script deve ser uma classe com metodo `extrair(caminho)`
    - Retorne array de hashes
    - Trate erros graciosamente
    - Inclua comentarios explicativos
  PROMPT
  
  def self.generate(schema)
    response = LlmService.chat(
      system: SYSTEM_PROMPT,
      message: schema.to_json
    )
    
    # Valida que e Ruby valido
    validar_script(response)
    
    response
  end
  
  def self.validar_script(script)
    # Tenta compilar
    RubyVM::InstructionSequence.compile(script)
  rescue SyntaxError => e
    raise "Script gerado com erro de sintaxe: #{e.message}"
  end
end
```

---

## Exemplo de Script Gerado

### IA gera para CSV de produtos:

```ruby
# extracted_scripts/csv_produtos_20260728.rb
# Script auto-gerado por MarketPulse IA
# Data: 2026-07-28
# Formato: CSV (delimitador: ;)

require 'csv'

class CsvProdutosExtractor
  def self.extrair(caminho)
    registros = []
    
    CSV.foreach(caminho, col_sep: ';', headers: true) do |row|
      registros << {
        'codigo' => row['Cod']&.strip,
        'produto' => row['Prod']&.strip,
        'preco' => normalizar_moeda(row['Val']),
        'estoque' => row['Qtd']&.to_i,
        'categoria' => row['Cat']&.strip
      }
    end
    
    registros
  end
  
  private
  
  def self.normalizar_moeda(valor)
    return nil if valor.nil?
    valor.gsub(',', '.').to_f
  end
end
```

---

## Extracao de Scripts para HTML

```ruby
# Script gerado para HTML com tabelas
class HtmlTabelaExtractor
  def self.extrair(caminho)
    require 'nokogiri'
    
    doc = Nokogiri::HTML(File.read(caminho))
    registros = []
    
    doc.css('table').each do |tabela|
      cabecalhos = tabela.css('th').map(&:text).map(&:strip)
      
      tabela.css('tr').each do |linha|
        cells = linha.css('td').map(&:text).map(&:strip)
        next if cells.empty?
        
        registro = cabecalhos.zip(cells).to_h
        registros << normalizar(registro)
      end
    end
    
    registros
  end
  
  private
  
  def self.normalizar(hash)
    hash.transform_values do |v|
      case v
      when /^\d+[.,]\d{2}$/ then v.gsub(',', '.').to_f
      when /^\d+$/ then v.to_i
      when '' then nil
      else v
      end
    end
  end
end
```

---

## Extracao de JSON Aninhado

```ruby
# Script gerado para JSON com nesting
class JsonNestedExtractor
  def self.extrair(caminho)
    dados = JSON.parse(File.read(caminho))
    registros = []
    
    # Encontra array mais profundo
    array = encontrar_array(dados)
    
    array&.each do |item|
      registros << {
        'codigo' => item['codigo'],
        'produto' => item['nome'] || item['produto'],
        'preco' => item['preco']&.to_f,
        'estoque' => item['qtd']&.to_i || item['estoque']&.to_i
      }
    end
    
    registros
  end
  
  private
  
  def self.encontrar_array(obj, depth = 0)
    return nil if depth > 5
    
    if obj.is_a?(Array) && obj.first.is_a?(Hash)
      obj
    elsif obj.is_a?(Hash)
      obj.each_value do |v|
        result = encontrar_array(v, depth + 1)
        return result if result
      end
    end
    nil
  end
end
```

---

## Execucao de Scripts

```ruby
# app/services/script_executor.rb
class ScriptExecutor
  def self.execute(script_content, file_path)
    # Salva script temporario
    temp_file = Tempfile.new(['script', '.rb'])
    temp_file.write(script_content)
    temp_file.close
    
    # Carrega e executa
    load temp_file.path
    classe = File.basename(temp_file.path, '.rb').camelize.constantize
    registros = classe.extrair(file_path)
    
    # Limpa
    temp_file.unlink
    
    registros
  rescue => e
    Rails.logger.error("Erro ao executar script: #{e.message}")
    []
  end
end
```

---

## API

```bash
# Gerar script a partir de schema
POST /api/scripts/generate
{
  "schema_id": 1,
  "formato": "csv"
}

# Resposta
{
  "id": 1,
  "script": "class CsvProdutosExtractor...",
  "skill_id": 1
}

# Executar script
POST /api/scripts/1/execute
{
  "file_path": "/tmp/novo_arquivo.csv"
}

# Resposta
{
  "registros_extraidos": 669,
  "erros": 0
}
```
