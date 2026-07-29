# Controllers — Orquestracao HTTP

> Controllers sao FINOS. Recebem, chamam Model, devolvem.

---

## ApplicationController

```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::API
  rescue_from ActiveRecord::RecordNotFound, with: :not_found
  rescue_from ActiveRecord::RecordInvalid, with: :unprocessable
  
  private
  
  def not_found
    render json: { error: 'Nao encontrado' }, status: :not_found
  end
  
  def unprocessable(exception)
    render json: { error: exception.message }, status: :unprocessable_entity
  end
end
```

---

## SchemasController

```ruby
# app/controllers/schemas_controller.rb
class SchemasController < ApplicationController
  # GET /schemas
  def index
    @schemas = Schema.recentes
    render json: @schemas.map { |s| schema_json(s) }
  end
  
  # GET /schemas/:id
  def show
    @schema = Schema.find(params[:id])
    render json: schema_json(@schema)
  end
  
  # DELETE /schemas/:id
  def destroy
    @schema = Schema.find(params[:id])
    @schema.destroy
    render json: { success: true }
  end
  
  private
  
  def schema_json(s)
    {
      id: s.id,
      arquivo: s.arquivo_origem,
      formato: s.formato,
      colunas: s.colunas,
      total_registros: s.total_registros,
      confianca: s.confianca,
      created_at: s.created_at
    }
  end
end
```

---

## DataController

```ruby
# app/controllers/data_controller.rb
class DataController < ApplicationController
  # GET /schemas/:schema_id/data
  def index
    @records = Datum.filtros(params[:schema_id], filter_params)
    render json: @records.map { |r| datum_json(r) }
  end
  
  # GET /schemas/:schema_id/data/:id
  def show
    @record = Datum.find(params[:id])
    render json: datum_json(@record)
  end
  
  # POST /schemas/:schema_id/data
  def create
    @record = Datum.new(
      schema_id: params[:schema_id],
      data: record_params
    )
    @record.save!
    render json: datum_json(@record), status: :created
  end
  
  # PUT /schemas/:schema_id/data/:id
  def update
    @record = Datum.find(params[:id])
    @record.update!(data: @record.data.merge(record_params))
    render json: datum_json(@record)
  end
  
  # DELETE /schemas/:schema_id/data/:id
  def destroy
    @record = Datum.find(params[:id])
    @record.destroy
    render json: { success: true }
  end
  
  # GET /schemas/:schema_id/stats
  def stats
    @schema = Schema.find(params[:schema_id])
    
    resultado = {
      total: Datum.por_schema(params[:schema_id]).count,
      colunas: {}
    }
    
    @schema.colunas_nomes.each do |coluna|
      tipo = @schema.coluna_por_nome(coluna)&.dig('tipo_detectado')
      
      if tipo.in?(%w[numero moeda])
        resultado[:colunas][coluna] = Datum.estatisticas_coluna(params[:schema_id], coluna)
      elsif tipo == 'texto'
        contagem = Datum.contagem_por(params[:schema_id], coluna)
        resultado[:colunas][coluna] = {
          valores_unicos: contagem.size,
          top_5: contagem.first(5)
        }
      end
    end
    
    render json: resultado
  end
  
  private
  
  def filter_params
    params.permit(:sort, :order, :limit, :offset, :q, :schema_id)
  end
  
  def record_params
    params.require(:data).permit!
  end
  
  def datum_json(r)
    {
      id: r.id,
      schema_id: r.schema_id,
      data: r.data,
      created_at: r.created_at,
      updated_at: r.updated_at
    }
  end
end
```

---

## ImportsController

```ruby
# app/controllers/imports_controller.rb
class ImportsController < ApplicationController
  # POST /imports
  def create
    arquivo = params[:file]
    
    # 1. Detecta formato
    formato = FormatDetector.detect(arquivo)
    
    # 2. Extrai schema
    schema_data = SchemaDetector.extract(arquivo, formato)
    
    # 3. Salva schema
    @schema = Schema.create!(
      arquivo_origem: arquivo.original_filename,
      formato: formato,
      colunas: schema_data[:colunas],
      total_registros: schema_data[:total],
      confianca: schema_data[:confianca]
    )
    
    # 4. Parseia e salva registros
    records = FileParser.parse(arquivo, formato)
    records.each do |rec|
      Datum.create!(schema_id: @schema.id, data: rec)
    end
    
    render json: { schema_id: @schema.id, registros: records.size }, status: :created
  end
  
  # POST /imports/preview
  def preview
    arquivo = params[:file]
    formato = FormatDetector.detect(arquivo)
    schema_data = SchemaDetector.extract(arquivo, formato)
    sample = FileParser.parse(arquivo, formato, limit: 10)
    
    render json: {
      schema: schema_data,
      sample: sample,
      formato: formato
    }
  end
end
```

---

## EnrichmentsController

```ruby
# app/controllers/enrichments_controller.rb
class EnrichmentsController < ApplicationController
  # POST /schemas/:schema_id/enrich
  def create
    @schema = Schema.find(params[:schema_id])
    
    job = ImportJob.create!(
      schema_id: @schema.id,
      status: :pending,
      total: @schema.total_registros
    )
    
    # Enriquecimento roda em background via Sidekiq
    EnrichmentWorker.perform_async(job.id)
    
    render json: { job_id: job.id, status: 'pending' }
  end
  
  # GET /enrichments/status/:job_id
  def status
    @job = ImportJob.find(params[:job_id])
    render json: {
      id: @job.id,
      status: @job.status,
      total: @job.total,
      processados: @job.processados,
      erros: @job.erros
    }
  end
end
```

---

## ChatsController

```ruby
# app/controllers/chats_controller.rb
class ChatsController < ApplicationController
  # POST /chat
  def create
    message = params[:message]
    context = params[:context]
    history = params[:history] || []
    
    # 1. Monta contexto dos dados
    data_context = context || montar_contexto
    
    # 2. Chama IA
    response = ChatAiService.chat(message, data_context, history)
    
    # 3. Verifica se tem acao
    action = ActionParser.parse(response)
    
    # 4. Executa acao se existir
    if action.present?
      ActionExecutor.execute(action)
    end
    
    render json: { response: response, action: action }
  end
  
  private
  
  def montar_contexto
    # Resumo dos dados atuais
    {
      total_schemas: Schema.count,
      total_registros: Datum.count,
      schemas: Schema.all.map { |s|
        { id: s.id, arquivo: s.arquivo_origem, registros: s.total_registros }
      }
    }
  end
end
```

---

## SkillsController

```ruby
# app/controllers/skills_controller.rb
class SkillsController < ApplicationController
  # GET /skills
  def index
    @skills = Skill.recentes
    render json: @skills
  end
  
  # GET /skills/search?q=X
  def search
    @skills = Skill.buscar(params[:q])
    render json: @skills
  end
  
  # GET /skills/:id
  def show
    @skill = Skill.find(params[:id])
    render json: @skill
  end
  
  # POST /skills
  def create
    @skill = Skill.create!(skill_params)
    render json: @skill, status: :created
  end
  
  # PUT /skills/:id
  def update
    @skill = Skill.find(params[:id])
    @skill.update!(skill_params)
    render json: @skill
  end
  
  # DELETE /skills/:id
  def destroy
    @skill = Skill.find(params[:id])
    @skill.destroy
    render json: { success: true }
  end
  
  private
  
  def skill_params
    params.permit(:name, :description, :triggers, :content)
  end
end
```

---

## ConfigsController

```ruby
# app/controllers/configs_controller.rb
class ConfigsController < ApplicationController
  # GET /config/providers
  def providers
    config = ConfigService.load
    render json: config[:providers]
  end
  
  # POST /config/providers
  def update_provider
    ConfigService.update_provider(
      params[:provider_id],
      params[:action_type],
      params[:data]
    )
    render json: { success: true }
  end
  
  # GET /config/serpapi
  def serpapi
    config = ConfigService.load
    key = config[:SerpAPI_KEY] || ''
    
    render json: {
      hasKey: key.present?,
      maskedKey: key.present? ? "#{key[0..3]}...#{key[-4..]}" : ''
    }
  end
end
```
