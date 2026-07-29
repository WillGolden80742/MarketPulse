# Skills — Scripts Reutilizaveis

> Cada script gerado vira uma Skill que pode ser reaproveitada.

---

## Conceito

Quando a IA gera um script de extracao, ele automaticamente vira uma **Skill**:

1. Script gerado → salvo como Skill
2. Skill tem nome, descricao e triggers
3. Proximo arquivo parecido → usa a mesma Skill
4. Skills podem ser editadas e melhoradas

---

## Fluxo

```
Arquivo X importado
  ↓
IA gera script "CsvProdutosExtractor"
  ↓
Script salvo como Skill:
  nome: "import-csv-produtos"
  triggers: "csv, produtos, catalogo"
  content: "# Script de extracao..."
  ↓
Proximo CSV de produtos chega
  ↓
Sistema busca skills por triggers
  ↓
Encontra "import-csv-produtos"
  ↓
USA O MESMO SCRIPT (nao precisa gerar de novo)
```

---

## db/migrate/006_create_extraction_scripts.rb

```ruby
class CreateExtractionScripts < ActiveRecord::Migration[7.1]
  def change
    create_table :extraction_scripts do |t|
      t.references :schema, foreign_key: true
      t.references :skill, foreign_key: true
      t.string :nome, null: false
      t.text :script_content, null: false
      t.string :formato
      t.json :triggers
      t.json :colunas_mapeadas
      t.integer :vezes_utilizado, default: 0
      t.datetime :ultimo_uso
      t.timestamps
    end
    
    add_index :extraction_scripts, :nome, unique: true
    add_index :extraction_scripts, :formato
  end
end
```

---

## app/models/extraction_script.rb

```ruby
class ExtractionScript < ApplicationRecord
  belongs_to :schema, optional: true
  belongs_to :skill, optional: true
  
  validates :nome, presence: true, uniqueness: true
  validates :script_content, presence: true
  
  scope :por_formato, ->(f) { where(formato: f) }
  scope :mais_utilizados, -> { order(vezes_utilizado: :desc) }
  scope :recentes, -> { order(updated_at: :desc) }
  
  # Busca skill por triggers
  def self.buscar_para_dados(formato, colunas)
    # Primeiro: busca por formato
    candidates = por_formato(formato)
    
    # Depois: verifica quais colunas batem
    candidates.find do |script|
      colunas_script = script.colunas_mapeadas&.values || []
      colunas_dados = colunas.map { |c| c['nome_normalizado'] }
      
      # Pelo menos 50% das colunas batem
      intersecao = colunas_script & colunas_dados
      intersecao.size >= colunas_dados.size * 0.5
    end
  end
  
  # Registra uso
  def registrar_uso!
    increment!(:vezes_utilizado)
    update!(ultimo_uso: Time.current)
  end
end
```

---

## app/models/skill.rb (atualizado)

```ruby
class Skill < ApplicationRecord
  has_many :extraction_scripts, dependent: :destroy
  
  validates :name, presence: true, uniqueness: true
  
  scope :import_skills, -> { where('name LIKE ?', 'import-%') }
  scope :por_trigger, ->(t) { where('triggers ILIKE ?', "%#{t}%") }
  
  def self.buscar_para_arquivo(formato, colunas_sample)
    # Busca skills de importacao
    import_skills.find do |skill|
      triggers = skill.triggers&.split(',')&.map(&:strip) || []
      
      # Verifica se algum trigger bate com o formato
      triggers.include?(formato) ||
      colunas_sample.any? { |c| triggers.include?(c.downcase) }
    end
  end
  
  # Cria skill a partir de script
  def self.de_script(script)
    create!(
      name: "import-#{script.formato}-#{script.nome.parameterize}",
      description: "Script auto-gerado para #{script.formato}",
      triggers: [script.formato, *script.colunas_mapeadas&.values].compact.join(', '),
      content: script.script_content
    )
  end
end
```

---

## app/services/ai_script_generator.rb (atualizado)

```ruby
class AiScriptGenerator
  def self.generate_and_save(schema)
    # 1. Gera script
    script_content = AiScriptGenerator.generate(schema)
    
    # 2. Salva como ExtractionScript
    script = ExtractionScript.create!(
      schema: schema,
      nome: "#{schema.formato}_#{schema.id}",
      script_content: script_content,
      formato: schema.formato,
      colunas_mapeadas: schema.colunas.map { |c|
        [c['nome_original'], c['nome_normalizado']]
      }.to_h
    )
    
    # 3. Cria Skill correspondente
    skill = Skill.de_script(script)
    script.update!(skill: skill)
    
    { script: script, skill: skill }
  end
end
```

---

## Reaproveitamento

### Cenario 1: Mesmo formato

```
1. Usuario importa "produtos.csv"
2. IA gera script "CsvProdutosExtractor"
3. Script vira Skill "import-csv-produtos"
4. Usuario importa "estoque.csv" (mesmo formato)
5. Sistema encontra Skill "import-csv-produtos"
6. USA O MESMO SCRIPT (nao gera de novo)
```

### Cenario 2: Formato parecido

```
1. Skill "import-csv-produtos" existe
2. Novo CSV tem colunas: codigo, nome, valor, qtd
3. Sistema verifica: 50%+ das colunas batem
4. USA a Skill existente (com adaptacao minima)
```

### Cenario 3: Formato novo

```
1. Nenhuma Skill existe para esse formato
2. IA gera script novo
3. Script vira nova Skill
4. Proxima vez, ja existe
```

---

## API

```bash
# Listar skills
GET /api/skills

# Buscar skill para arquivo
POST /api/skills/match
{
  "formato": "csv",
  "colunas": ["codigo", "produto", "preco"]
}

# Resposta
{
  "skill_id": 1,
  "nome": "import-csv-produtos",
  "confianca": 0.85,
  "script": "class CsvProdutosExtractor..."
}

# Criar skill manualmente
POST /api/skills
{
  "name": "import-csv-custom",
  "triggers": "csv, vendas, faturamento",
  "content": "class CsvVendasExtractor..."
}
```

---

## Beneficios

| Beneficio | Descricao |
|-----------|-----------|
| **Velocidade** | Reusa scripts existentes |
| **Consistencia** | Mesmo formato = mesmo script |
| **Aprendizado** | Skills melhoram com o tempo |
| **Reutilizacao** | Uma skill serve para N arquivos |
| **Manutenibilidade** | Script centralizado, facil de atualizar |
