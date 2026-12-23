# 🏛️ TRINITY (Temporal Regulatory Intelligence Network) — monitoramento de incerteza regulatória com IA, de documentos a um índice temporal

### Python · NLP · Embeddings · LLM (OpenAI) · pandas · Streamlit · Jupyter · Docker

> *Real-Time Regulatory Uncertainty Monitoring with AI* — monitoramento de incerteza regulatória em tempo real com IA.

![license](https://img.shields.io/badge/license-MIT-4a5563)

## Status

🟢 **Concluído — Projeto de portfólio / Research Engineering**

Sistema de **Inteligência Artificial para análise e quantificação de incerteza regulatória**, estruturado como um pipeline de processamento de documentos que combina ingestão, NLP, embeddings, classificação por LLM, agregação temporal e visualização.

A implementação atual contempla o pipeline principal, notebook exploratório, dashboard em Streamlit, estrutura modular em Python e opções de execução local via script ou Docker.

> **Observação:** integrações e validações externas adicionais, como correlação com VIX, credit spreads e deploy em cloud, permanecem como evoluções futuras.

---

## Descrição / Contexto

O **TRINITY** foi desenvolvido para transformar documentos regulatórios e informações econômicas em sinais estruturados de **incerteza regulatória**.

O sistema organiza o processamento em cinco etapas principais:

```mermaid
flowchart LR
    n1["Ingestion"]
    n2["Preprocessing"]
    n3["Embeddings"]
    n4["LLM Classification"]
    n5["Temporal Index"]
    n1 --> n2 --> n3 --> n4 --> n5
```

O resultado é uma série temporal de indicadores que pode ser utilizada para exploração de padrões de incerteza, mudanças regulatórias, volatilidade e possíveis anomalias.

---

## Problema

Instituições regulatórias publicam grandes volumes de documentos que podem conter:

* mudanças de política;
* linguagem condicional;
* ambiguidades;
* decisões pendentes;
* novos temas regulatórios;
* alterações de orientação.

A análise manual desses documentos dificulta o acompanhamento contínuo e a consolidação de sinais em uma estrutura quantitativa.

---

## 🎯 Solução

O TRINITY automatiza o fluxo:

1. Coleta de documentos;
2. Divisão semântica e preservação de contexto;
3. Geração de embeddings;
4. Classificação de sinais de incerteza com LLMs;
5. Agregação dos scores em índices temporais;
6. Monitoramento de volatilidade e anomalias;
7. Disponibilização dos resultados em dashboard.

---

## 🏗️ Arquitetura

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        n1["Data Sources<br/>(Fed / SEC / News)"] --> n2["Preprocessing & Chunking"] --> n3["Embeddings Generation"] --> n4["Vector Store<br/>(FAISS / ChromaDB)"] --> n5["LLM Classification"]
    end
    subgraph R2[" "]
        direction LR
        n6["Probabilistic Scoring"] --> n7["Temporal Aggregation"] --> n8["Regulatory Uncertainty Index"] --> n9["Dashboard / API"]
    end
    R1 --> R2
    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
```

---

### Pipeline

#### 1. Ingestion

Responsável pela coleta das fontes utilizadas no pipeline.

#### Fontes previstas

* Federal Reserve;
* SEC EDGAR;
* Notícias econômicas.

**Implementação:**

```text
src/ingestion/regulatory_docs.py
```

---

#### 2. Preprocessing

Documentos são processados em **chunks semânticos de aproximadamente 512 tokens**, com overlap para preservar contexto entre segmentos.

**Implementação:**

```text
src/preprocessing/chunking.py
```

---

#### 3. Embeddings

O texto é convertido em representações vetoriais utilizando **Sentence Transformers**.

Configuração principal:

```text
Model:
sentence-transformers/all-MiniLM-L6-v2
```

Dimensão utilizada:

```text
384 dimensions
```

Esses embeddings permitem buscas e comparações semânticas entre os documentos processados.

**Implementação:**

```text
src/embeddings/embedding_generator.py
```

---

#### 4. Classification

A camada de classificação utiliza LLMs para identificar sinais associados à incerteza regulatória.

#### Sinais analisados

* Linguagem ambígua;
* Condicionalidade;
* Incompletude;
* Mudanças de política;
* Novos tópicos regulatórios.

Exemplos:

```text
"pode"
"poderia"
"se"
"desde que"
"TBD"
"pending"
```

#### Output

O classificador produz:

* Score de incerteza;
* Confidence;
* Signals;
* Keywords;
* Domínio.

**Implementação:**

```text
src/llm/uncertainty_classifier.py
```

---

#### 5. Temporal Index

Os scores são agregados em uma série temporal utilizando ponderação temporal:

```text
Index(t) =
Σ(score × confidence × peso_temporal)
------------------------------------
        Σ(pesos)
```

#### Recursos

* Índices por domínio;
* EMA smoothing;
* Análise de volatilidade;
* Detecção de anomalias;
* Série temporal consolidada.

**Implementação:**

```text
src/modeling/uncertainty_index.py
```

---

## ⚙️ Funcionalidades

* Ingestão de documentos regulatórios;
* Processamento e chunking semântico;
* Geração de embeddings;
* Busca vetorial;
* Classificação de incerteza por LLM;
* Detecção de ambiguidade;
* Detecção de condicionalidade;
* Detecção de mudanças regulatórias;
* Construção de índice temporal;
* Subíndices por domínio;
* EMA smoothing;
* Análise de volatilidade;
* Detecção de anomalias;
* Dashboard interativo em Streamlit;
* Execução via notebook;
* Execução via script;
* Execução via Docker.

---

## Domínios do Índice

A arquitetura prevê subíndices para diferentes áreas:

```text
Credit
Market
Operational
```

Isso permite analisar a evolução da incerteza por domínio em vez de utilizar somente um indicador agregado.

---

## Dashboard

O projeto utiliza **Streamlit** para disponibilizar uma interface de exploração dos resultados.

Executar:

```bash
streamlit run dashboard/app.py
```

Interface:

```text
http://localhost:8501
```

O dashboard utiliza os resultados gerados pelo pipeline para apresentar distribuições, séries temporais e análises por domínio.

---

## Outputs

### Dados

```text
data/processed/index_pipeline.csv
```

Série temporal principal do índice.

```text
data/processed/scores_pipeline.csv
```

Scores brutos por chunk.

```text
data/embeddings/embeddings.json
```

Cache das representações vetoriais.

---

### Visualizações

```text
data/processed/distributions.png
data/processed/temporal_index.png
data/processed/domain_analysis.png
data/processed/high_uncertainty_by_domain.png
```

#### Principais visualizações

* Distribuição dos scores;
* Evolução temporal do índice;
* Breakdown por domínio;
* Eventos com maior nível de incerteza.

---

## 📁 Estrutura do repositório

```text
TRINITY/
├── src/
│   ├── ingestion/                      # regulatory_docs.py: documentos regulatórios
│   ├── preprocessing/                  # chunking.py: segmentação do texto
│   ├── embeddings/                     # embedding_generator.py
│   ├── llm/                            # uncertainty_classifier.py
│   ├── modeling/                       # uncertainty_index.py: índice de incerteza
│   ├── utils/ · visualization/         # pacotes ainda sem módulos
│   └── main.py                         # ponto de entrada
├── dashboard/                          # app.py
├── notebooks/                          # exploratory_analysis.ipynb
├── docs/                               # methodology.md
├── generate_demo_data.py               # popula dados de exemplo
├── run_notebook.bat · run_notebook.sh  # atalhos para o notebook
└── EXPLICACAO_PROJETO.md · TRINITY_OVERVIEW.md · config.yaml · requirements.txt · Dockerfile
```

Não versionado (ver [`.gitignore`](.gitignore)): `data/raw/`, `data/processed/` e os JSON de `data/embeddings/` (gerados na execução), logs, caches e ambientes virtuais.

---

## ▶️ Como rodar localmente

### Pré-requisitos

* Python 3.10+
* pip
* Jupyter Notebook ou JupyterLab
* Docker (opcional)
* Chave de API do provedor LLM utilizado

---

### Opção 1 — Setup rápido no Windows

```cmd
run_notebook.bat
```

---

### Opção 2 — Instalação manual

#### Criar ambiente virtual

```bash
python -m venv venv
```

Linux/macOS:

```bash
source venv/bin/activate
```

Windows:

```cmd
venv\Scripts\activate
```

#### Instalar dependências

```bash
pip install -r requirements.txt
```

#### Configurar variáveis

```bash
cp .env.example .env
```

Edite o arquivo `.env` conforme o provedor utilizado.

---

## Executar o Pipeline

### Notebook

```bash
jupyter notebook notebooks/exploratory_analysis.ipynb
```

O notebook apresenta o fluxo completo de exploração e análise.

---

### Script

```bash
python src/main.py --mode full
```

---

### Docker

Build:

```bash
docker build -t regulatory-uncertainty-index .
```

Execução:

```bash
docker run \
  -e OPENAI_API_KEY=sk-... \
  regulatory-uncertainty-index
```

---

## Configuração

Arquivo:

```text
config.yaml
```

Exemplo:

```yaml
pipeline:
  chunk_size: 512
  embedding_model: "sentence-transformers/all-MiniLM-L6-v2"
  llm_model: "gpt-3.5-turbo"

index:
  smoothing_window: 7
  ema_alpha: 0.3
  volatility_window: 30

sources:
  fed_statements:
    enabled: true

  sec_filings:
    enabled: true

  news:
    enabled: true
```

---

## Environment Variables

Criar:

```text
.env
```

Exemplo:

```bash
OPENAI_API_KEY=sk-your-api-key-here
DATABASE_URL=postgresql://user:password@localhost/regulatory_db
VECTOR_STORE_PATH=./data/embeddings/
DEBUG=false
LOG_LEVEL=INFO
```

> **Nunca faça commit de chaves reais ou credenciais no repositório.**

Utilize `.env.example` para disponibilizar apenas o template das configurações.

---

## 🛠️ Tecnologias

| Camada         | Tecnologias                   |
| -------------- | ----------------------------- |
| Linguagem      | Python                        |
| LLM            | OpenAI API · Anthropic Claude |
| Embeddings     | Sentence Transformers         |
| Vector Store   | FAISS · ChromaDB              |
| NLP            | LangChain                     |
| Dados          | Pandas · NumPy · SciPy        |
| Banco          | PostgreSQL                    |
| API            | FastAPI                       |
| Dashboard      | Streamlit                     |
| Infraestrutura | Docker                        |
| Configuração   | YAML · Environment Variables  |

---

## 🚀 Aplicações — Casos de Uso

A arquitetura foi projetada para explorar aplicações como:

#### Risk Management

Monitorar a evolução do índice de incerteza e identificar alterações relevantes no ambiente regulatório.

#### Trading Research

Investigar possíveis relações entre variações da incerteza regulatória e indicadores financeiros.

#### Policy Monitoring

Identificar domínios regulatórios com maior concentração de sinais de incerteza.

#### Early Warning

Detectar mudanças abruptas ou anomalias na série temporal.

> Esses cenários representam possibilidades de aplicação e pesquisa do projeto. Não constituem validação de desempenho financeiro ou recomendação de investimento.

---

## 🧠 Validação

A metodologia prevista para validação do índice contempla:

#### Event-Based Validation

Comparação dos sinais produzidos com eventos regulatórios ou de mercado conhecidos.

#### Temporal Consistency

Análise da consistência temporal da série e da autocorrelação.

#### Drift Detection

Monitoramento da estabilidade do índice ao longo do tempo.

#### Interpretability

Rastreabilidade dos sinais agregados até os documentos e chunks que contribuíram para sua composição.

---

## 📊 Resultados e Saídas

O pipeline pode gerar estatísticas como:

```text
Score statistics:
  Mean: ...
  Std Dev: ...
  Min: ...
  Max: ...

Index Statistics:
  Mean: ...
  Std Dev: ...
  Autocorrelation: ...
```

Os valores devem ser interpretados como **resultados da execução específica do pipeline e do conjunto de documentos utilizado**, e não como métricas universais do sistema.

---

## O que este projeto demonstra

* Engenharia de dados aplicada a documentos;
* NLP e processamento semântico;
* Embeddings e busca vetorial;
* Integração de LLMs;
* Classificação estruturada com modelos de linguagem;
* Modelagem temporal;
* Agregação probabilística;
* Detecção de anomalias;
* Construção de indicadores quantitativos;
* Desenvolvimento de dashboards;
* Organização modular de projetos de Research Engineering;
* Integração entre IA, dados e análise financeira/regulatória.

---

## Arquitetura de Código

O projeto separa responsabilidades em módulos independentes:

```mermaid
flowchart LR
    n1["Ingestion"] --> n2["Preprocessing"] --> n3["Embeddings"] --> n4["LLM Classification"] --> n5["Modeling"] --> n6["Visualization"]
```

Essa separação permite evoluir individualmente a fonte de dados, modelo de embeddings, provedor LLM, método de agregação e camada de apresentação.

---

## Deployment

### Docker Local

```bash
docker build -t regulatory-uncertainty-index .
docker run \
  -e OPENAI_API_KEY=sk-... \
  regulatory-uncertainty-index
```

### AWS Lambda

A estrutura contempla uma possibilidade de deployment em AWS Lambda:

```bash
pip install \
  -r requirements-lambda.txt \
  -t package/

cd package

zip -r ../function.zip .

cd ..

aws lambda create-function \
  --function-name regulatory-uncertainty \
  --runtime python3.10 \
  --zip-file fileb://function.zip
```

### Kubernetes

Também existe estrutura para evolução do deployment:

```bash
kubectl apply -f k8s/deployment.yaml

kubectl port-forward \
  svc/regulatory-uncertainty \
  8000:8000
```

> Essas opções representam caminhos de infraestrutura do projeto. O fato de existirem comandos de deployment no README não significa, por si só, que o sistema esteja atualmente publicado nesses ambientes.

---

## Troubleshooting

#### `ModuleNotFoundError: No module named 'jupyter'`

```bash
pip install jupyter notebook
```

#### Erro 401 da OpenAI

Verifique a variável:

```bash
OPENAI_API_KEY
```

e confirme que a chave está configurada corretamente.

#### `No module named 'pandas'`

```bash
pip install -r requirements.txt
```

#### Notebook não abre no navegador

Utilize a URL informada pelo terminal:

```text
http://localhost:8888/?token=...
```

#### Dashboard vazio

Execute o pipeline/notebook antes de abrir o dashboard:

```bash
jupyter notebook notebooks/exploratory_analysis.ipynb
```

---

## 🗺️ Roadmap

### Próximas evoluções

#### Dados e Modelagem

* Integração mais ampla com APIs do Federal Reserve;
* Integração com SEC EDGAR;
* Novas fontes de notícias econômicas;
* Fine-tuning de LLMs para o domínio regulatório;
* Avaliação mais robusta do índice.

#### Validação Quantitativa

* Comparação com VIX;
* Credit spreads;
* Eventos macroeconômicos;
* Estudos de correlação;
* Backtesting de sinais;
* Análise de estabilidade temporal.

#### Engenharia

* API REST para consulta em tempo real;
* Dashboard web mais completo;
* Deployment em AWS;
* Processamento contínuo;
* Monitoramento do pipeline;
* Expansão para múltiplos idiomas.

#### Pesquisa

* Nowcasting;
* Análise causal;
* Identificação dos documentos que mais influenciam o índice;
* Integração experimental com sistemas de decisão e pesquisa quantitativa.

---

## ⚠️ Limitações

* O índice depende da qualidade e cobertura das fontes de dados;
* A classificação de incerteza depende do modelo LLM utilizado;
* Mudanças de modelo podem alterar os scores produzidos;
* Correlação com indicadores financeiros ainda requer validação específica;
* O índice não deve ser interpretado isoladamente como indicador financeiro ou recomendação de investimento;
* A qualidade dos resultados depende da configuração temporal, corpus e parâmetros utilizados.

---

## 📚 Documentação — Referências Técnicas

#### Documentação

* [`docs/methodology.md`](docs/methodology.md)
* [`EXPLICACAO_PROJETO.md`](EXPLICACAO_PROJETO.md)
* [`TRINITY_OVERVIEW.md`](TRINITY_OVERVIEW.md)

#### Código

* `src/`

#### Notebook

* [`notebooks/exploratory_analysis.ipynb`](notebooks/exploratory_analysis.ipynb)

Esses componentes concentram a metodologia, implementação e fluxo de experimentação do projeto.

---

## 🕓 Histórico do Desenvolvimento

Principais etapas registradas no desenvolvimento:

```text
7af225f feat: add project overview and streamlit dashboard
da46f4e refactor: integrate notebook with complete pipeline from src
1d8aff9 docs: add notebook setup and execution guide
82a035d refactor: remove employment-related content
c928448 docs: add getting started guide
65e715d feat: initial project setup
```

---

> **TRINITY é um projeto de pesquisa aplicada em IA, NLP e modelagem quantitativa, desenvolvido para transformar informação regulatória não estruturada em sinais analisáveis e rastreáveis.**

---

## Status

🟢 **Concluído — projeto de portfólio / Research Engineering.** Pipeline principal, notebook exploratório, dashboard Streamlit e execução local via script ou Docker implementados; correlação com VIX, credit spreads e deploy em cloud permanecem como evoluções futuras.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE).
