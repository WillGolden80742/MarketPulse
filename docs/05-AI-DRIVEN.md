# AI-Driven — IA Decide o Schema

> A IA le os dados e DECIDE quais sao as colunas, nomes e tipos.

---

## Conceito

O sistema NAO tem detector heuristico fixo. A **IA e quem decide**:

1. **Le** o conteudo do arquivo
2. **Analisa** a estrutura
3. **Decide** quais colunas existem
4. **Nomeia** as colunas (com nomes significativos)
5. **Infere** os tipos
6. **Gera** o schema

---

## Fluxo

```
Arquivo (JSON/CSV/HTML/Texto)
  ↓
[Chunk Splitter] → Divide em pedacos se grande
  ↓
[IA Schema Service]
  ↓
  ├── Le amostra do arquivo
  ├── Envia para LLM com prompt
  ├── IA responde com schema proposto
  ├── Valida schema
  └── Retorna schema final
  ↓
[Salva Schema + Dados]
  ↓
[Gera Script de Extracao]
  ↓
[Script vira Skill]
```

---

## Prompt para IA

```ruby
# lib/ai/schema_analyzer.rb
class AiSchemaAnalyzer
  SYSTEM_PROMPT = <<~PROMPT
    Voce e um analisador de dados. Analise o conteudo abaixo e retorne um JSON com:
    
    {
      "colunas": [
        {
          "nome_original": "nome como aparece no arquivo",
          "nome_normalizado": "nome_padrao_minusculo",
          "tipo_detectado": "texto|numero|moeda|url|data|boolean|codigo",
          "descricao": "o que essa coluna representa"
        }
      ],
      "total_estimado": numero_de_registros,
      "confianca": 0.0_a_1.0,
      "observacoes": "observacoes sobre a qualidade dos dados"
    }
    
    REGRAS:
    - Nomes devem ser significativos e descritivos
    - Tipo moeda: numeros com ponto ou virgula decimal
    - Tipo codigo: alfanumerico curto (4-6 chars)
    - Tipo data: formatos de data conhecidos
    - Se nao tem certeza, marque como "texto"
    - NUNCA invente colunas que nao existem
  PROMPT
  
  def self.analyze(conteudo, formato)
    # Envia para LLM
    response = LlmService.chat(
      system: SYSTEM_PROMPT,
      message: "Formato: #{formato}\n\nConteudo:\n#{conteudo[0..3000]}"
    )
    
    # Parseia resposta
    schema = JSON.parse(response)
    
    # Valida
    validar_schema(schema)
    
    schema
  end
  
  def self.validar_schema(schema)
    raise "Colunas vazias" if schema['colunas'].blank?
    raise "Tipos invalidos" unless schema['colunas'].all? { |c| 
      c['tipo_detectado'].in?(%w[text numero moeda url data boolean codigo])
    }
  end
end
```

---

## Exemplo de Uso

### Entrada: CSV com cabecalhos ruins

```csv
"Cod";"Prod";"Val";"Qtd"
"4420";"Cabo Adapt";"8,16";"4"
```

### IA Decidiu:

```json
{
  "colunas": [
    {
      "nome_original": "Cod",
      "nome_normalizado": "codigo",
      "tipo_detectado": "codigo",
      "descricao": "Codigo identificador do produto"
    },
    {
      "nome_original": "Prod",
      "nome_normalizado": "produto",
      "tipo_detectado": "texto",
      "descricao": "Nome/descricao do produto"
    },
    {
      "nome_original": "Val",
      "nome_normalizado": "preco",
      "tipo_detectado": "moeda",
      "descricao": "Preco unitario em R$"
    },
    {
      "nome_original": "Qtd",
      "nome_normalizado": "estoque",
      "tipo_detectado": "numero",
      "descricao": "Quantidade em estoque"
    }
  ],
  "total_estimado": 669,
  "confianca": 0.85,
  "observacoes": "Cabecalhos abreviados, mas dados consistentes"
}
```

---

## Para Arquivos Grandes (Chunks)

Quando o arquivo e grande (> 50KB), o sistema:

1. Divide em chunks de 20-30 linhas
2. IA analisa cada chunk
3. Consolida os schemas
4. Gera schema unico

```ruby
# Exemplo de processamento por chunks
chunks = ChunkSplitter.split(file, size: 30)
schemas = chunks.map { |chunk| AiSchemaAnalyzer.analyze(chunk, formato) }
schema_final = AiSchemaAnalyzer.merge_schemas(schemas)
```

---

## IA com Liberdade

A IA tem **liberdade total** para:

- **Renomear** colunas (mesmo que o arquivo tenha outro nome)
- **Reorganizar** ordem das colunas
- **Detectar** colunas ocultas (ex: extrair marca do nome do produto)
- **Ignorar** colunas irrelevantes
- **Criar** colunas calculadas (ex: valor_estoque = preco * estoque)
- **Sugerir** melhorias nos dados

### Exemplo: IA cria coluna calculada

```json
{
  "colunas": [
    {"nome_normalizado": "preco", "tipo_detectado": "moeda"},
    {"nome_normalizado": "estoque", "tipo_detectado": "numero"},
    {
      "nome_normalizado": "valor_total",
      "tipo_detectado": "moeda",
      "calculada": true,
      "formula": "preco * estoque"
    }
  ]
}
```

---

## API

```bash
# IA analisa arquivo
POST /api/schema/analyze
Content-Type: multipart/form-data

file: arquivo.csv

# Resposta
{
  "schema": {
    "colunas": [...],
    "total_estimado": 669,
    "confianca": 0.85
  },
  "script_gerado": "class CsvProdutosExtractor...",
  "skill_id": 1
}
```
