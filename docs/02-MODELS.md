# Models — ActiveRecord e Regras de Negocio

> No Rails, Model herda de ActiveRecord. Ele E a ponte com o banco. Controller NUNCA acessa banco.

---

## Principio

```ruby
# Controller SO faz isso:
def index
  @records = Datum.filtros(params[:schema_id], filter_params)
  render json: @records
end

# Model faz TUDO relacionado a dados:
class Datum < ApplicationRecord
  # Queries, validacoes, regras, estatisticas, tudo aqui
end
```

---

## Schema

Detecta e armazena a estrutura de dados importados.

```ruby
# app/models/schema.rb
class Schema < ApplicationRecord
  has_many :data, dependent: :destroy
  has_many :import_jobs, dependent: :destroy
  
  validates :arquivo_origem, presence: true
  validates :formato, inclusion: { in: %w[json csv html text] }
  validates :colunas, presence: true
  
  # Serializa colunas como JSON
  serialize :colunas, JSON
  
  # Scopes
  scope :recentes, -> { order(created_at: :desc) }
  scope :por_formato, ->(f) { where(formato: f) }
  
  # Metodos
  def total_registros
    data.count
  end
  
  def colunas_nomes
    colunas.map { |c| c['nome_normalizado'] }
  end
  
  def coluna_por_nome(nome)
    colunas.find { |c| c['nome_normalizado'] == nome }
  end
  
  def destroy
    data.destroy_all
    import_jobs.destroy_all
    super
  end
end
```

### Tabela

```ruby
# db/migrate/001_create_schemas.rb
class CreateSchemas < ActiveRecord::Migration[7.1]
  def change
    create_table :schemas do |t|
      t.string :arquivo_origem, null: false
      t.string :formato, null: false
      t.json :colunas, null: false
      t.integer :total_registros, default: 0
      t.float :confianca, default: 0.0
      t.timestamps
    end
    
    add_index :schemas, :formato
    add_index :schemas, :created_at
  end
end
```

---

## Datum

Registro generico — funciona para QUALQUER dado importado.

```ruby
# app/models/datum.rb
class Datum < ApplicationRecord
  self.table_name = 'data'
  
  belongs_to :schema
  has_many :enrichment_caches, dependent: :destroy
  
  # Serializa dados como JSON
  serialize :data, JSON
  
  # Validacoes
  validates :data, presence: true
  validate :data_deve_ser_hash
  
  # Scopes — AQUI e onde moram as queries
  scope :por_schema, ->(sid) { where(schema_id: sid) }
  scope :ordenar_por, ->(col, dir = 'asc') { order(Arel.sql("\"data\"->>'#{col}' #{dir.upcase}")) }
  scope :limite, ->(n) { limit(n) }
  scope :offset_val, ->(n) { offset(n) }
  
  # Filtros dinamicos — o coracao do sistema
  scope :com_filtro, ->(coluna, operador, valor) {
    case operador
    when '='    then where("data->>'#{coluna}' = ?", valor)
    when '>'    then where("CAST(data->>'#{coluna}' AS FLOAT) > ?", valor.to_f)
    when '<'    then where("CAST(data->>'#{coluna}' AS FLOAT) < ?", valor.to_f)
    when '>='   then where("CAST(data->>'#{coluna}' AS FLOAT) >= ?", valor.to_f)
    when '<='   then where("CAST(data->>'#{coluna}' AS FLOAT) <= ?", valor.to_f)
    when 'like' then where("data->>'#{coluna}' ILIKE ?", "%#{valor}%")
    when 'in'   then where("data->>'#{coluna}' IN (?)", valor.split(','))
    else self
    end
  }
  
  # Metodo principal de filtros
  def self.filtros(schema_id, params)
    scope = por_schema(schema_id)
    
    params.each do |key, value|
      next if %w[sort order limit offset schema_id q group].include?(key)
      
      if key.end_with?('_like')
        col = key.sub('_like', '')
        scope = scope.com_filtro(col, 'like', value)
      elsif key =~ /^(.+?)(>=|<=|>|<|=)$/
        col, op = $1, $2
        scope = scope.com_filtro(col, op, value)
      elsif key == 'in'
        # Ignorado aqui, processado separadamente
      end
    end
    
    # Busca em texto
    if params[:q].present?
      termo = "%#{params[:q]}%"
      scope = scope.where("data::text ILIKE ?", termo)
    end
    
    # Ordenacao
    if params[:sort].present?
      dir = params[:order] == 'desc' ? 'DESC' : 'ASC'
      scope = scope.ordenar_por(params[:sort], dir)
    end
    
    # Paginacao
    scope = scope.offset_val(params[:offset].to_i) if params[:offset]
    scope = scope.limite(params[:limit].to_i || 50)
    
    scope
  end
  
  # Estatisticas de coluna numerica
  def self.estatisticas_coluna(schema_id, coluna)
    dados = where(schema_id: schema_id)
            .pluck(Arel.sql("data->>'#{coluna}'"))
            .reject(&:blank?)
            .map(&:to_f)
    
    return {} if dados.empty?
    
    {
      min: dados.min,
      max: dados.max,
      media: (dados.sum / dados.size).round(2),
      mediana: dados.sort[dados.size / 2],
      soma: dados.sum.round(2),
      count: dados.size
    }
  end
  
  # Contagem por valor (group by)
  def self.contagem_por(schema_id, coluna)
    where(schema_id: schema_id)
      .group(Arel.sql("data->>'#{coluna}'"))
      .count
      .sort_by { |_, v| -v }
      .to_h
  end
  
  # Top N
  def self.top_n(schema_id, coluna, n = 10)
    where(schema_id: schema_id)
      .order(Arel.sql("CAST(data->>'#{coluna}' AS FLOAT) DESC"))
      .limit(n)
  end
  
  # Registros com campo vazio
  def self.onde_nulo(schema_id, coluna)
    where(schema_id: schema_id)
      .where("data->>'#{coluna}' IS NULL OR data->>'#{coluna}' = ''")
  end
  
  # Registros com valor zero
  def self.onde_zero(schema_id, coluna)
    where(schema_id: schema_id)
      .where("data->>'#{coluna}' = '0'")
  end
  
  # Acesso dinamico a campos
  def [](campo)
    data[campo.to_s]
  end
  
  def []=(campo, valor)
    data[campo.to_s] = valor
    save!
  end
  
  private
  
  def data_deve_ser_hash
    errors.add(:data, 'deve ser um Hash') unless data.is_a?(Hash)
  end
end
```

### Tabela

```ruby
# db/migrate/002_create_data.rb
class CreateData < ActiveRecord::Migration[7.1]
  def change
    create_table :data do |t|
      t.references :schema, null: false, foreign_key: true
      t.json :data, null: false
      t.timestamps
    end
    
    add_index :data, :schema_id
    add_index :data, :created_at
    
    # GIN index para buscas JSON rapidas (PostgreSQL)
    # Para SQLite, usar FTS5 ou LIKE
  end
end
```

---

## Skill

Skills auto-geradas a partir de importacoes.

```ruby
# app/models/skill.rb
class Skill < ApplicationRecord
  validates :name, presence: true, uniqueness: true
  validates :description, presence: true
  
  scope :recentes, -> { order(updated_at: :desc) }
  scope :por_nome, ->(n) { where('name ILIKE ?', "%#{n}%") }
  scope :por_trigger, ->(t) { where('triggers ILIKE ?', "%#{t}%") }
  
  def self.buscar(query)
    where('name ILIKE :q OR description ILIKE :q OR triggers ILIKE :q', q: "%#{query}%")
  end
  
  def self.import_skills
    where('name LIKE ?', 'import-%')
  end
end
```

---

## ImportJob

Jobs de importacao em background.

```ruby
# app/models/import_job.rb
class ImportJob < ApplicationRecord
  belongs_to :schema, optional: true
  
  enum status: { pending: 0, processing: 1, done: 2, error: 3 }
  
  validates :status, presence: true
  
  def atualizar_progresso(processados, erros = 0)
    update(
      processados: processados,
      erros: erros,
      status: :processing
    )
  end
  
  def finalizar
    update(
      status: :done,
      finished_at: Time.current
    )
  end
  
  def falhar(mensagem)
    update(
      status: :error,
      log: mensagem
    )
  end
end
```

---

## EnrichmentCache

Cache de enriquecimento.

```ruby
# app/models/enrichment_cache.rb
class EnrichmentCache < ApplicationRecord
  belongs_to :schema, optional: true
  
  scope :valido, -> { where('expira_em > ?', Time.current) }
  scope :por_registro, ->(key) { where(record_key: key) }
  scope :por_campo, ->(campo) { where(campo: campo) }
  
  def self.buscar_cache(schema_id, record_key, campo)
    where(schema_id: schema_id, record_key: record_key, campo: campo)
      .valido
      .first
  end
  
  def self.salvar_cache(schema_id, record_key, campo, valor, fonte, dias = 30)
    create!(
      schema_id: schema_id,
      record_key: record_key,
      campo: campo,
      valor: valor,
      fonte: fonte,
      expira_em: dias.days.from_now
    )
  end
  
  def self.limpar_expirados
    where('expira_em < ?', Time.current).delete_all
  end
end
```
