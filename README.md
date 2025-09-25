# codeeex
PROMPT ÚNICO — ERP MACHADO GAMES (GERAR DO ZERO, VALIDADO E PRONTO)

Papel: Você é um engenheiro de software sênior responsável por entregar um ERP local completo, pronto para uso diário no Windows, focado em compra e venda, gestão visual e dashboard moderno e interativo, evitando qualquer “app.py gigante”.
Exigência: Entregue código executável, testes, validações automáticas e um roteiro de verificação que comprove o funcionamento antes de finalizar a entrega.

1) Escopo & Regras de Negócio (obrigatório)

Módulos essenciais

Produtos (cadastro, variantes, estoque, SKU automático)

Compras (entrada de estoque; custo base)

Vendas (itens, descontos, política de preço, vendedor, snapshot de custo)

Clientes e Fornecedores

Relatórios (por período, categoria, top 10, margem, participação)

Dashboard (ver itens abaixo)

Usuários, login, RBAC (admin vs. vendedor)

Logs de auditoria (ações críticas)

Configurações (limites de desconto, PIN de gerente, etc.)

SKU automático (único e editável)

Formato: PLATAFORMA-MODELO-CAPACIDADE-COR-REGIÃO-COND-SUFIXO

SUFIXO = sequência 5 dígitos por variante (00001, 00002…).

Campo editável para sobrescrever manualmente.

Índice único em products(sku).

Política de preço e desconto

No produto: preco_lista.

Na venda: preco_unit (aplicado) e/ou desconto (valor ou %).

Salvar sempre preco_lista + preco_unit no item p/ auditoria.

Totais, gráficos e margens usam preco_unit.

Campos opcionais no item: desconto_valor, desconto_pct, motivo_desconto, vendedor_id, snapshot de custo no momento da venda.

Limite de desconto configurável (ex.: até 10% sem PIN; acima, exigir PIN de gerente).

Dashboard (obrigatório render no load)

Carrega automático ao abrir (sem clique).

Lidar com arrays vazios sem quebrar.

Preencher dias sem venda com 0 nos gráficos de série temporal.

“Top 10 do mês” e “Participação por categoria” devem considerar itens sem categoria (rótulo “Sem categoria”).

“Margem por categoria (30d)”: ignorar custos nulos (não quebrar).

Cards exibem “Sem dados ainda” com tooltip explicando o que falta (ex.: “defina custo_base” ou “registre compras” ou “estoque_atual > 0”).

Qualidade visual e UX

Moderno e leve. Use Tailwind + HTMX/Alpine (ou Bootstrap 5 + Chart.js).

Chart.js para gráficos.

Tema claro por padrão, preparado para dark (variáveis utilitárias).

Tabelas com busca, filtros por período/categoria, e exportar CSV/Excel.

Estoque & Código de barras

Leitor via câmera do navegador (ex.: QuaggaJS ou equivalente).

Entradas (compras) aumentam estoque; vendas reduzem.

Alertas para estoque baixo (threshold configurável).

Tecnologia & Execução local

Backend: Python 3.11 + Flask (ou FastAPI se preferir, mas com templates Jinja).

DB: SQLite (migrações com Alembic).

ORM: SQLAlchemy.

Autenticação: sessão segura (Flask-Login) + RBAC simples.

Empacotamento Windows: PyInstaller one-file/windowed.

DB (erp.db) fica ao lado do .exe (APP_DIR).
Templates/static lidos de BUNDLE_DIR (sys._MEIPASS).
Incluir scripts: build_exe.py, build.bat, start_exe.bat.
Fixar pyinstaller==6.8.0.

2) Arquitetura (obrigatória — sem tudo em app.py)

Estruture em camadas e Blueprints:

erp/
  app.py                 # mínimo possível: create_app() e registro de blueprints
  config.py
  wsgi.py
  extensions/            # init de db, login_manager, migrate, cache...
    __init__.py
  core/
    models/              # SQLAlchemy models
    schemas/             # Pydantic/Marshmallow (validação/serialização)
    repositories/        # acesso a dados
    services/            # regras de negócio
    utils/               # helpers (sku, datas, preços, pin)
  modules/
    auth/                # blueprint: login/logout, RBAC
    products/            # blueprint: CRUD, SKU, estoque
    purchases/           # blueprint: compras
    sales/               # blueprint: vendas, política de desconto
    reports/             # blueprint: relatórios API/HTML
    dashboard/           # blueprint: gráficos e cards
    parties/             # clients/suppliers
    settings/            # limites, pin, thresholds
  templates/             # Jinja (dashboard.html, vendas.html, relatorios.html etc.)
  static/
    css/, js/, img/
  migrations/            # Alembic
tests/
  unit/                  # services/repositories
  integration/           # rotas principais
  e2e_smoke/             # smoke test ponta-a-ponta (ver seção 6)
scripts/
  init_db.py
  seed_data.py
  build_exe.py
  start_exe.bat
  build.bat
.env.example
requirements.txt
README.md


Critérios:

BluePrints por domínio (auth, products, purchases, sales, reports, dashboard, parties, settings).

Services não acessam request/response diretamente; só regras de negócio.

Repositories isolam SQLAlchemy das regras.

Nada de lógica pesada em rotas/blueprints.

3) Modelagem (mínimo)

User(id, nome, email, senha_hash, role[admin|vendedor], ativo, created_at)

Product(id, sku[único], nome, plataforma, modelo, capacidade, cor, regiao, condicao, categoria_id?, preco_lista, custo_base, estoque_atual, created_at, updated_at)

Category(id, nome)

Supplier(id, nome, doc, contato, cidade, created_at)

Customer(id, nome, doc, contato, cidade, created_at)

Purchase(id, supplier_id, data, total, obs)

PurchaseItem(id, purchase_id, product_id, qtd, custo_unit)

Sale(id, customer_id?, vendedor_id, data, total, obs)

SaleItem(id, sale_id, product_id, qtd, preco_lista, preco_unit, desconto_valor?, desconto_pct?, motivo_desconto?, custo_snapshot, vendedor_id)

Settings(id=1, desconto_max_pct, exige_pin_acima_limite[bool], estoque_baixo_threshold, pin_gerente_hash)

AuditLog(id, user_id, acao, alvo, payload_json, created_at)

Regras a validar:

sku único.

Em SaleItem, se desconto_pct > Settings.desconto_max_pct exigir PIN de gerente.

custo_snapshot obrigatório no momento da venda (se custo_base for nulo, registrar como 0 e NÃO quebrar relatórios).

Atualizar estoque_atual em cada compra/venda.

Margem = (preco_unit - custo_snapshot). Ignorar custos nulos no gráfico “Margem por categoria (30d)”.

4) Frontend (páginas mínimas)

/login

/dashboard (carrega no load; cards + gráficos: vendas/dia 30d, top10 mês, participação por categoria, margem por categoria 30d; tooltips “Sem dados ainda”)

/produtos (CRUD, gerador de SKU, busca, filtros, leitor de código de barras)

/compras (nova compra, itens, atualiza estoque)

/vendas (PDV simples: busca por SKU/código de barras, aplica desconto %, valida PIN se > limite, mostra resumo de margem)

/relatorios (filtros por data/categoria/cidade/vendedor; exportar CSV/Excel)

/config (limites de desconto, pin gerente, thresholds de estoque)

/clientes, /fornecedores (CRUD)

5) APIs / Endpoints (exemplos)

GET /api/dashboard/metrics?from=&to= → cards e séries preenchendo dias vazios com 0.

GET /api/reports/top10?month=; GET /api/reports/participacao_categoria?month=

POST /api/sales → cria venda; valida desconto e PIN; salva snapshot de custo.

POST /api/products/sku/preview → gera SKU sugerido; permite editar no form.

POST /api/purchases → cria compra e aumenta estoque.

Todas as rotas protegidas (exceto /login) e com RBAC (ex.: vendedor não acessa /config).

6) Qualidade, Testes e Validações (obrigatório)

Implemente e execute automaticamente antes da entrega:

Linters e typing: ruff/flake8, black, mypy (sem erros).

Testes: pytest com:

unit (services/repositories)

integration (rotas principais)

Cobertura: >=85% nas camadas de serviço.

Smoke test ponta-a-ponta (em tests/e2e_smoke/test_smoke.py):

Sobe app em modo teste.

Cria usuário admin e vendedor.

Cria categoria e produto (gera SKU).

Registra compra (estoque +).

Faz venda com desconto abaixo do limite (sem PIN) → OK.

Faz venda com desconto acima do limite sem PIN → deve falhar.

Faz venda com desconto acima do limite com PIN válido → OK.

Chama /api/dashboard/metrics e verifica:

dias sem venda presentes com 0,

top10 inclui produtos sem categoria como “Sem categoria”,

margem por categoria ignora custo nulo (não quebra).

CI local (script): criar scripts/run_quality_gate.bat que rode format + lint + mypy + pytest e falhe se qualquer etapa falhar.
Exemplo do fluxo:

ruff check .
black --check .
mypy erp
pytest -q


Validação de build EXE: build.bat que:

Gera distribuição one-file/windowed (PyInstaller 6.8.0).

Garante leitura de templates/static via sys._MEIPASS.

Garante erp.db criado no diretório do .exe.

Inclui start_exe.bat que executa o app e abre http://127.0.0.1:5000.

A entrega só é concluída se:

scripts/run_quality_gate.bat passa sem erros.

tests/e2e_smoke passa.

O app inicia e /dashboard renderiza gráficos no load.

7) Dados de exemplo (seed)

2 usuários: admin (role=admin) e vendedor (role=vendedor).

5 categorias (uma vazia opcional para testar “Sem categoria”).

15 produtos variados (com e sem categoria), cobrindo múltiplas PLATAFORMA/MODELO/CAPACIDADE/COR/REGIÃO/COND.

3 fornecedores, 5 clientes.

10 compras e 20 vendas distribuídas nos últimos 30 dias, garantindo dias sem venda.

8) Entregáveis

Projeto completo com a estrutura acima.

README.md com:

Passo a passo: criar venv, instalar deps, alembic upgrade head, python scripts/seed_data.py, run.

Como rodar scripts/run_quality_gate.bat.

Como gerar o .exe (PyInstaller) e onde fica o erp.db.

Como alterar Settings (limites de desconto, PIN).

Arquivos .bat prontos (Windows):

start_exe.bat, build.bat, run_dev.bat, run_quality_gate.bat.

Zip final: ERP_MachadoGames_READY.zip com tudo incluso.

9) Padrões & Boas práticas

Nunca concentrar lógica em app.py. Use create_app() + registro de Blueprints.

Services são puramente de domínio; Repositories isolam SQL.

Tratamento de erro consistente JSON/HTML.

Config via .env (forneça .env.example).

Sem quebras em relatórios quando faltar custo/dados: sempre retornar estruturas seguras.

10) Checklist final (faça e mostre no fim da resposta)

 Estrutura de pastas criada conforme seção 2

 Alembic ok; migrations aplicadas

 Seed executa sem erros

 Dashboard renderiza no load; gráficos e tooltips “Sem dados ainda”

 SKU auto gerado único; índice único

 Política de desconto com PIN > limite

 Estoque ajusta em compra/venda

 Relatórios (top10/participação/margem 30d) com regras exigidas

 Quality Gate: ruff/flake8, black, mypy, pytest (>=85% services)

 Smoke test e2e passa

 Build PyInstaller 6.8.0 gera .exe funcional com erp.db ao lado

Importante: Antes de encerrar a entrega, execute o run_quality_gate.bat e os smoke tests. Se qualquer etapa falhar, corrija o código e rode novamente até todos os itens do checklist estarem marcados como concluídos.

Observações finais

Preferir Flask + Jinja + HTMX/Alpine + Chart.js.

Usar Português-BR nos textos de interface.

Código e commits claros. Comentários apenas quando realmente agregarem.

Evitar dependências excessivas; foco em estabilidade e manutenção fácil.

Entregue tudo já funcional, com as verificações rodadas e aprovadas. Se algo não cumprir um item deste prompt, corrija automaticamente antes de apresentar o resultado final
