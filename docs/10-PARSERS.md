# Parsers — Leitura de Arquivos

> Cada formato tem seu parser. Todos convertem para formato interno.

---

## lib/parsers/

```
lib/parsers/
├── csv_parser.rb
├── json_parser.rb
├── html_parser.rb
└── text_parser.rb
```

---

## CSV Parser

```ruby
# lib/parsers/csv_parser.rb
require 'csv'

class CsvParser
  def self.parse(conteudo)
    delimiter = detectar_delimitador(conteudo.lines.first)
    
    CSV.parse(
      conteudo,
      col_sep: delimiter,
      headers: true,
      skip_blanks: true
    ).map do |row|
      normalizar_valores(row.to_h)
    end
  end
  
  private
  
  def self.detectar_delimitador(linha)
    contagem = {
      ';' => linha.count(';'),
      ',' => linha.count(','),
      "\t" => linha.count("\t")
    }
    contagem.max_by { |_, v| v }.first
  end
  
  def self.normalizar_valores(hash)
    hash.transform_values do |v|
      case v
      when /^\d+[.,]\d{2}$/ then v.gsub(',', '.').to_f
      when /^\d+$/ then v.to_i
      when /^https?:\/\// then v
      when '' then nil
      else v
      end
    end
  end
end
```

---

## JSON Parser

```ruby
# lib/parsers/json_parser.rb
class JsonParser
  def self.parse(conteudo)
    dados = JSON.parse(conteudo)
    
    registros = if dados.is_a?(Array)
      dados
    elsif dados.is_a?(Hash)
      encontrar_array(dados) || [dados]
    else
      [{ 'valor' => dados }]
    end
    
    registros.map { |r| r.is_a?(Hash) ? r : { 'valor' => r } }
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

## HTML Parser

```ruby
# lib/parsers/html_parser.rb
require 'nokogiri'

class HtmlParser
  def self.parse(conteudo)
    doc = Nokogiri::HTML(conteudo)
    registros = []
    
    doc.css('table').each do |tabela|
      cabecalhos = tabela.css('th').map(&:text).map(&:strip)
      next if cabecalhos.empty?
      
      tabela.css('tr').each do |linha|
        cells = linha.css('td').map(&:text).map(&:strip)
        next if cells.empty?
        
        registro = cabecalhos.zip(cells).to_h
        registros << normalizar_valores(registro)
      end
    end
    
    registros
  end
end
```

---

## Text Parser

```ruby
# lib/parsers/text_parser.rb
class TextParser
  def self.parse(conteudo)
    linhas = conteudo.lines.map(&:strip).reject(&:empty?)
    return [] if linhas.empty?
    
    separador = detectar_separador(linhas.first)
    
    registros_raw = linhas.map do |linha|
      if separador.is_a?(Regexp)
        linha.split(separador).map(&:strip)
      elsif separador
        linha.split(separador).map(&:strip)
      else
        [linha]
      end
    end
    
    if registros_raw.size > 1 && registros_raw.first.size > 1
      cabecalhos = registros_raw.first
      registros_raw[1..].map { |valores| cabecalhos.zip(valores).to_h }
    else
      registros_raw.map { |r| { 'texto' => r.join(' ') } }
    end
  end
  
  private
  
  def self.detectar_separador(linha)
    if linha.include?("\t") then "\t"
    elsif linha =~ /\s{2,}/ then /\s{2,}/
    elsif linha.count(';') > 1 then ';'
    elsif linha.count(',') > 1 then ','
    else nil
    end
  end
end
```
