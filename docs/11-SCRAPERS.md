# Scrapers — Cadeia de Busca Multi-Fonte

> Quando o dado nao existe localmente, o sistema busca na web.

---

## lib/scrapers/

```
lib/scrapers/
├── serpapi_scraper.rb
├── kabum_scraper.rb
├── mercadolivre_scraper.rb
├── amazon_scraper.rb
└── chain_scraper.rb
```

---

## Chain Scraper

```ruby
# lib/scrapers/chain_scraper.rb
class ChainScraper
  FONTES = [SerpapiScraper, KabumScraper, MercadolivreScraper, AmazonScraper].freeze
  
  def self.buscar(query)
    FONTES.each do |fonte|
      begin
        resultado = fonte.buscar(query)
        return resultado if resultado&.dig(:foto).present?
      rescue => e
        Rails.logger.warn("Erro na fonte #{fonte}: #{e.message}")
      end
    end
    { foto: '', descricao: '', fonte: '' }
  end
end
```

---

## SerpAPI Scraper

```ruby
# lib/scrapers/serpapi_scraper.rb
class SerpapiScraper
  def self.buscar(query)
    key = ConfigService.serpapi_key
    return nil if key.blank?
    
    response = HTTParty.get('https://serpapi.com/search', query: {
      engine: 'google', q: query, tbm: 'isch', api_key: key
    }, timeout: 15)
    
    return nil unless response.ok?
    
    img = response.dig('images_results', 0)
    return nil unless img
    
    { foto: img['original'] || img['thumbnail'], descricao: img['title'], fonte: 'serpapi' }
  end
end
```

---

## Kabum Scraper

```ruby
# lib/scrapers/kabum_scraper.rb
class KabumScraper
  def self.buscar(query)
    q = CGI.escape(query.normalize('NFD').gsub(/[\u0300-\u036f]/, ''))
    response = HTTParty.get("https://www.kabum.com.br/busca/#{q}", headers: { 'User-Agent' => 'Mozilla/5.0' }, timeout: 10)
    return nil unless response.ok?
    
    doc = Nokogiri::HTML(response.body)
    og_image = doc.at_css('meta[property="og:image"]')&.dig('content')
    return nil unless og_image&.include?('kabum')
    
    { foto: og_image, descricao: doc.at_css('meta[property="og:description"]')&.dig('content'), fonte: 'kabum' }
  end
end
```

---

## Mercado Livre Scraper

```ruby
# lib/scrapers/mercadolivre_scraper.rb
class MercadolivreScraper
  def self.buscar(query)
    q = CGI.escape(query)
    response = HTTParty.get("https://lista.mercadolivre.com.br/#{q}", headers: { 'User-Agent' => 'Mozilla/5.0' }, timeout: 10)
    return nil unless response.ok?
    
    doc = Nokogiri::HTML(response.body)
    link = doc.at_css('a[href*="mercadolivre.com.br/"]')&.dig('href')
    return nil unless link
    
    prod = HTTParty.get(link, headers: { 'User-Agent' => 'Mozilla/5.0' }, timeout: 10)
    return nil unless prod.ok?
    
    prod_doc = Nokogiri::HTML(prod.body)
    og_image = prod_doc.at_css('meta[property="og:image"]')&.dig('content')
    return nil unless og_image
    
    { foto: og_image, descricao: prod_doc.at_css('meta[property="og:description"]')&.dig('content'), fonte: 'mercadolivre' }
  end
end
```

---

## Amazon Scraper

```ruby
# lib/scrapers/amazon_scraper.rb
class AmazonScraper
  def self.buscar(query)
    q = CGI.escape(query)
    response = HTTParty.get("https://www.amazon.com.br/s?k=#{q}", headers: { 'User-Agent' => 'Mozilla/5.0' }, timeout: 10)
    return nil unless response.ok?
    
    doc = Nokogiri::HTML(response.body)
    link = doc.at_css('a[href*="/dp/"]')&.dig('href')
    return nil unless link
    
    prod = HTTParty.get("https://www.amazon.com.br#{link}", headers: { 'User-Agent' => 'Mozilla/5.0' }, timeout: 10)
    return nil unless prod.ok?
    
    prod_doc = Nokogiri::HTML(prod.body)
    og_image = prod_doc.at_css('meta[property="og:image"]')&.dig('content')
    return nil unless og_image
    
    { foto: og_image, descricao: prod_doc.at_css('meta[property="og:description"]')&.dig('content'), fonte: 'amazon' }
  end
end
```
