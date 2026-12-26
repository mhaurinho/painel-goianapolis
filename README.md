# Goianápolis em Números

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-%3E%3D1.46-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Plotly](https://img.shields.io/badge/Plotly-%3E%3D5.18-3F4F75?style=flat-square&logo=plotly&logoColor=white)](https://plotly.com/)
[![pandas](https://img.shields.io/badge/pandas-%3E%3D2.1-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Coleta mensal](https://img.shields.io/github/actions/workflow/status/mhaurinho/painel-goianapolis/coleta.yml?style=flat-square&label=coleta%20mensal)](https://github.com/mhaurinho/painel-goianapolis/actions/workflows/coleta.yml)

Painel público e gratuito com dados abertos da Prefeitura de Goianápolis (GO), código IBGE 5208400.

- **No ar:** https://goianapolis-em-numeros.streamlit.app
- **Código:** https://github.com/mhaurinho/painel-goianapolis
- **Contato:** maurolpx@hotmail.com

O painel lê CSVs em `dados/`, já versionados neste repositório. Os scripts em `coleta/` atualizam essas bases a partir das APIs públicas.

## Áreas cobertas

Despesas, receitas, IPTU, ISS, saúde, educação, assistência social, segurança, meio ambiente, infraestrutura, cultura, esporte e mobilidade urbana.

Todas as áreas têm o gasto municipal (SICONFI, despesa por função). Segurança, mobilidade, cultura, esporte e meio ambiente não têm indicadores municipais de resultado. IPTU, ISS e ITBI vêm da DCA (anual) do SICONFI. Detalhes em [`docs/esboco.md`](docs/esboco.md).

## Páginas

A navegação segue os grupos definidos em `app.py`. O **ano** e o modo de **valores nas séries** (nominais, corrigidos pelo IPCA ou por morador), escolhidos na barra lateral, valem para todas as páginas.

| Grupo | Páginas |
|---|---|
| Panorama | Visão geral · Alertas |
| Dinheiro | Receitas e tributos · Despesas · Com o que foi gasto · Pessoal (LRF) · Transferências · Projeção |
| Áreas | Saúde · Educação · Demais áreas · Capilaridade |
| Compras | Compras · Fornecedores |
| Confiança | Conciliação · Auditoria · Sobre os dados |
| Participe | Denúncia anônima |

A página **Denúncia anônima** não grava, envia nem registra nada: apenas monta um texto na tela e aponta para os canais oficiais (TCM-GO, Fala.BR/CGU, MPGO).

### Auditoria e Conciliação

Essas páginas mostram **pontos de atenção e indícios para verificação**, gerados por regras automáticas (participação de dispensa/inexigibilidade, outliers homologado/estimado por IQR, concentração de fornecedores, objetos repetidos perto do limite de dispensa, gap entre gasto contratável estimado e contratações no PNCP).

**Não são acusações.** O PNCP só tem cobertura razoável a partir de 2023/2024 e o SICONFI é agregado por função, então não existe correspondência linha a linha entre gasto e contratação.

## Fontes

Integradas no painel:

- SICONFI / Tesouro Nacional: RREO Anexos 01 e 02, DCA Anexos I-C e I-D, RGF Anexo 01 e MSC (API)
- PNCP: contratações e contratos (API)
- IBGE: Censo 2022 e estimativas de população (API)
- Transferegov: transferências especiais (API)
- Banco Central (SGS, série 433): IPCA mensal, para valores corrigidos pela inflação

Não integradas (testadas sem sucesso): INEP/IDEB, DATASUS/FNS/FNDE, API do Portal da Transparência federal (exige chave), RREO Anexos 08 e 12.

Lista completa em [`dados/fontes.md`](dados/fontes.md).

## Como rodar localmente

Requisitos: Python 3.12 (versão usada no GitHub Actions) e `pip`. Os CSVs de `dados/` já vêm no clone, então a coleta é opcional na primeira execução.

1. Clone o repositório e entre na pasta:

```bash
git clone https://github.com/mhaurinho/painel-goianapolis.git
cd painel-goianapolis
```

2. Crie o ambiente virtual e instale as dependências:

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

3. Suba o painel:

```bash
streamlit run app.py
```

O Streamlit abre o endereço local (em geral `http://localhost:8501`).

4. (Opcional) Atualize as bases a partir das APIs e rode os testes:

```bash
python coleta/siconfi.py        # RREO Anexos 01 e 02
python coleta/siconfi_extra.py  # DCA (IPTU/ISS/ITBI e despesa por elemento) e RGF (pessoal)
python coleta/siconfi_msc.py    # MSC: despesa por área × item × fonte (folha por área)
python coleta/ipca.py           # IPCA (Banco Central), para valores corrigidos pela inflação
python coleta/pncp.py           # contratações e contratos
python coleta/ibge.py           # população
python coleta/transferegov.py   # transferências especiais
python coleta/validar.py        # devolve bases que encolheram mais de 10%
python -m unittest discover -s tests -v
```

## Publicar no Streamlit Community Cloud

1. Envie este projeto ao GitHub (branch `main`), incluindo os CSVs de `dados/`.
2. Acesse https://share.streamlit.io e clique em **Sign in with GitHub**.
3. Clique em **New app** (ou "Create app" > "Deploy a public app from GitHub").
4. Escolha o repositório, branch **main** e arquivo principal **app.py**.
5. Clique em **Deploy**. Atalho direto: https://share.streamlit.io/deploy?repository=mhaurinho/painel-goianapolis&branch=main&mainModule=app.py
   O site fica em um endereço `*.streamlit.app`.
6. Para atualizar os dados, rode os scripts de coleta e faça commit e push dos CSVs. O app reinicia sozinho.

O arquivo [`railway.json`](railway.json) descreve o start do Streamlit em um deploy Nixpacks (`streamlit run app.py` com `$PORT`).

## Atualização automática

Todo dia 5 o GitHub Actions ([`.github/workflows/coleta.yml`](.github/workflows/coleta.yml)) roda os coletores, devolve a versão anterior de qualquer base que encolher mais de 10% (`coleta/validar.py`), roda os testes e faz commit das bases novas. O Streamlit Cloud reinicia sozinho.

Para rodar fora do dia 5: aba **Actions** → *Coleta mensal dos dados* → *Run workflow*.

## Privacidade

CPFs de fornecedores pessoa física (e o CPF embutido no nome de MEIs) são mascarados na coleta (`coleta/privacidade.py`), no formato `***.456.789-**`. CNPJs são mantidos.

## Estrutura

```
painel-goianapolis/
├── app.py                         # painel, navegação e páginas principais
├── ui.py                          # tema Plotly, cartões de KPI e formato brasileiro
├── valores.py                     # séries nominais, IPCA ou por morador
├── dados_siconfi.py               # leitura do RREO Anexo 02 e agrupamento por área
├── conferencias.py                # hierarquia da despesa e conferências
├── gastos.py                      # despesa por elemento (DCA) e compras do PNCP
├── msc.py                         # MSC: área, item, fonte e órgão
├── analises.py                    # regras da Auditoria e da Conciliação
├── alertas.py                     # alertas de gasto frente à média histórica
├── pagina_pessoal.py
├── pagina_gastos.py
├── pagina_auditoria.py
├── pagina_conciliacao.py
├── pagina_fornecedores.py
├── pagina_projecao.py
├── pagina_capilaridade.py
├── pagina_denuncia.py
├── assets/logo.svg                # logo da barra lateral
├── coleta/
│   ├── siconfi.py                 # RREO Anexos 01 e 02
│   ├── siconfi_extra.py           # DCA e RGF
│   ├── siconfi_msc.py             # MSC
│   ├── pncp.py                    # contratações e contratos
│   ├── ibge.py                    # população
│   ├── transferegov.py            # transferências especiais
│   ├── ipca.py                    # IPCA (Banco Central)
│   ├── municipio.py               # IBGE 5208400 e CNPJ do município
│   ├── privacidade.py             # máscara de CPF (LGPD)
│   └── validar.py                 # devolve bases que encolheram demais
├── dados/                         # CSVs publicados
│   └── fontes.md
├── docs/esboco.md                 # esboço do painel e levantamento de fontes
├── tests/                         # unittest: conferências, gastos, MSC, valores
├── .streamlit/config.toml         # tema visual
├── .github/workflows/coleta.yml   # coleta mensal
├── .editorconfig
├── railway.json
└── requirements.txt
```
