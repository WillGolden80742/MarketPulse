# Workflow Git/VSCode/GitHub

> Como versionar, commitar e push para GitHub usando VSCode.

---

## Configuracao Inicial

### 1. Criar repositorio no GitHub

1. Acesse github.com
2. Clique em "New repository"
3. Nome: `marketpulse`
4. Descricao: "Sistema universal de importacao e gerenciamento de dados"
5. Selecione: Public ou Private
6. Clique em "Create repository"

### 2. Conectar VSCode ao repositorio

```bash
# No terminal do VSCode (Ctrl + ~)
cd /home/user/Downloads/Produtos
git init
git remote add origin https://github.com/SEU_USER/marketpulse.git
```

### 3. Configurar Git

```bash
git config user.name "Seu Nome"
git config user.email "seu@email.com"
```

---

## Fluxo de Trabalho

### 1. Criar branch para feature

```
main (producao)
  └── develop (desenvolvimento)
       └── feature/nome-da-feature
       └── feature/outra-feature
       └── fix/corrigir-bug
```

No VSCode:
1. Clique no nome da branch (canto inferior esquerdo)
2. Clique em "Create new branch"
3. Digite o nome: `feature/ai-schema-detection`

### 2. Fazer alteracoes

1. Edite os arquivos
2. O VSCode mostra as alteracoes no painel Source Control (Ctrl+Shift+G)

### 3. Stage e Commit

No VSCode:
1. Clique no painel Source Control (Ctrl+Shift+G)
2. Selecione os arquivos para stage (clique em "+")
3. Digite a mensagem de commit
4. Clique em "Commit" (ou Ctrl+Enter)

### 4. Push para GitHub

NoVSCode:
1. Clique no botao "..." no Source Control
2. Selecione "Push"
3. Ou use Ctrl+Shift+P → "Git: Push"

### 5. Criar Pull Request

1. Acesse github.com/SEU_USER/marketpulse
2. Clique em "Compare & pull request"
3. Selecione a branch `develop` como base
4. Adicione titulo e descricao
5. Clique em "Create pull request"

---

## Convencao de Commits

### Formato

```
<tipo>(<escopo>): <descricao>

[corpo]

[rodape]
```

### Tipos

| Tipo | Descricao | Exemplo |
|------|-----------|---------|
| `feat` | Nova feature | `feat(schema): IA detecta schema automaticamente` |
| `fix` | Correcao de bug | `fix(data): corrige filtro por preco` |
| `docs` | Documentacao | `docs: adiciona README` |
| `style` | Formatacao | `style: corrige indentation` |
| `refactor` | Refatoracao | `refactor(parser): extrai logica para service` |
| `test` | Testes | `test(datum): adiciona testes de filtros` |
| `chore` | Manutencao | `chore: atualiza dependencias` |
| `ci` | CI/CD | `ci: adiciona GitHub Actions` |
| `perf` | Performance | `perf(query): otimiza busca JSON` |

### Exemplos

```bash
# Feature
git commit -m "feat(schema): IA analisa arquivo e decide colunas"

# Fix
git commit -m "fix(data): corrige ordenacao por preco"

# Com corpo
git commit -m "feat(scripts): gera scripts de extracao

- IA gera script Ruby para cada formato
- Script vira Skill reutilizavel
- Adiciona testes para geracao

Closes #42"

# Breaking change
git commit -m "feat(api)!: muda formato de resposta

BREAKING CHANGE: formato de data agora e ISO8601"
```

---

## Branches

### Nomes

| Tipo | Padrao | Exemplo |
|------|--------|---------|
| Feature | `feature/descricao` | `feature/ai-schema` |
| Fix | `fix/descricao` | `fix/filtro-preco` |
| Hotfix | `hotfix/descricao` | `hotfix/security-patch` |
| Release | `release/versao` | `release/1.0.0` |
| Docs | `docs/descricao` | `docs/api-docs` |

### Fluxo

```
main ←── release/1.0.0 ←── develop ←── feature/ai-schema
                                  ←── feature/chunks
                                  ←── fix/filtro
```

---

## VSCode Extensions Recomendadas

| Extensao | Uso |
|----------|-----|
| **GitLens** | Historico detalhado do Git |
| **Git Graph** | Visualizacao de branches |
| **GitHub Pull Requests** | Gerenciar PRs no VSCode |
| **Ruby** | Suporte a Ruby |
| **RSpec** | Rodar testes |
| **ERB Helper** | Syntax highlight ERB |
| **Tailwind CSS** | CSS utility classes |

---

## Comandos Uteis

```bash
# Ver status
git status

# Ver alteracoes
git diff

# Ver historico
git log --oneline -10

# Ver branches
git branch -a

# Mudar de branch
git checkout feature/ai-schema

# Criar e mudar
git checkout -b feature/nova-feature

# Atualizar develop
git checkout develop
git pull origin develop

# Merge feature no develop
git checkout develop
git merge feature/ai-schema

# Deletar branch (apos merge)
git branch -d feature/ai-schema
git push origin --delete feature/ai-schema

# Stash (guardar alteracoes)
git stash
git stash pop

# Resetar (CUIDADO)
git reset --hard HEAD
```

---

## Tags

```bash
# Criar tag
git tag -a v1.0.0 -m "Release 1.0.0"

# Push tag
git push origin v1.0.0

# Listar tags
git tag -l
```

---

## Release no GitHub

1. Acesse github.com/SEU_USER/marketpulse
2. Clique em "Releases"
3. Clique em "Create a new release"
4. Selecione a tag `v1.0.0`
5. Adicione titulo e descricao
6. Clique em "Publish release"
