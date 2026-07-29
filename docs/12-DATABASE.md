# Database — Migracoes e Schema

> db/migrate/ — Estrutura do banco SQLite.

---

## database.yml

```yaml
# config/database.yml
default: &default
  adapter: sqlite3
  pool: 5
  timeout: 5000

development:
  <<: *default
  database: db/development.sqlite3

test:
  <<: *default
  database: db/test.sqlite3

production:
  <<: *default
  database: db/production.sqlite3
```

---

## 001_create_schemas.rb

```ruby
class CreateSchemas < ActiveRecord::Migration[7.1]
  def change
    create_table :schemas do |t|
      t.string :arquivo_origem, null: false
      t.string :formato, null: false, default: 'json'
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

## 002_create_data.rb

```ruby
class CreateData < ActiveRecord::Migration[7.1]
  def change
    create_table :data do |t|
      t.references :schema, null: false, foreign_key: true
      t.json :data, null: false
      t.timestamps
    end
    add_index :data, :schema_id
    add_index :data, :created_at
  end
end
```

---

## 003_create_skills.rb

```ruby
class CreateSkills < ActiveRecord::Migration[7.1]
  def change
    create_table :skills do |t|
      t.string :name, null: false
      t.text :description
      t.text :triggers
      t.text :content
      t.string :source_path
      t.timestamps
    end
    add_index :skills, :name, unique: true
    add_index :skills, :updated_at
  end
end
```

---

## 004_create_import_jobs.rb

```ruby
class CreateImportJobs < ActiveRecord::Migration[7.1]
  def change
    create_table :import_jobs do |t|
      t.references :schema, foreign_key: true
      t.integer :status, default: 0
      t.integer :total, default: 0
      t.integer :processados, default: 0
      t.integer :erros, default: 0
      t.text :log
      t.datetime :finished_at
      t.timestamps
    end
    add_index :import_jobs, :status
    add_index :import_jobs, :created_at
  end
end
```

---

## 005_create_enrichment_caches.rb

```ruby
class CreateEnrichmentCaches < ActiveRecord::Migration[7.1]
  def change
    create_table :enrichment_caches do |t|
      t.references :schema, foreign_key: true
      t.string :record_key, null: false
      t.string :campo, null: false
      t.text :valor
      t.string :fonte
      t.datetime :expira_em
      t.timestamps
    end
    add_index :enrichment_caches, [:record_key, :campo]
    add_index :enrichment_caches, :expira_em
  end
end
```

---

## 006_create_extraction_scripts.rb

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
