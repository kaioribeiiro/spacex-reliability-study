<div align="center">

# 🚀 SpaceX Reliability Study
### Evidência Estatística de Confiabilidade em Sistemas de Foguetes Reutilizáveis (2006–2022)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaioribeiiro/spacex-reliability-study/blob/main/notebooks/master_analysis.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy_%26_Statsmodels-Statistical_Inference-8CAAE6?logo=scipy&logoColor=white)
![SpaceX API](https://img.shields.io/badge/Data_Source-SpaceX_API_v4-005288)
![License](https://img.shields.io/badge/License-MIT-2ecc71)

<p align="center">
  Estudo estatístico empírico sobre o impacto da reutilização de propulsores orbitais de primeiro estágio (<i>boosters</i>) na confiabilidade das missões aeroespaciais da SpaceX.
</p>

[Pergunta de Pesquisa](#-pergunta-de-pesquisa-e-hipótese) •
[Resultados e Gráficos](#-principais-resultados-e-visualizações) •
[Pipeline e Dataset](#-arquitetura-de-dados-e-pipeline-etl) •
[Estrutura](#-estrutura-do-repositório) •
[Como Executar](#-como-executar-o-projeto) •
[Equipe](#-equipe-e-contexto-acadêmico)

</div>

---

## 🎯 Pergunta de Pesquisa e Hipótese

A reutilização de propulsores orbitais transformou a economia do setor aeroespacial, reduzindo drasticamente o custo por quilograma lançado em órbita. Contudo, sob a ótica da engenharia de confiabilidade, surge um questionamento fundamental:

> **A reutilização de foguetes afeta a confiabilidade das missões?**

* **Hipótese ($H_1$):** Propulsores reutilizados mantêm — ou superam — as taxas de confiabilidade operacional de propulsores em seu primeiro voo, demonstrando que os protocolos de inspeção, recondicionamento e qualificação pós-voo mitigam riscos de fadiga estrutural ao longo de múltiplos lançamentos.
* **Recorte Empírico:** **192 observações de boosters por missão** (provenientes de 178 lançamentos executados entre **2006 e 2022**), extraídas e validadas a partir da **SpaceX API v4**, com **97,40% de taxa de sucesso global** (187 sucessos e 5 falhas) e **0% de dados faltantes**.

---

## 📊 Principais Resultados e Visualizações

A investigação foi dividida em **quatro eixos analíticos complementares**, combinando estatística descritiva, intervalos de confiança binomiais (*Wilson Score*, IC 95%), testes exatos de Fisher/Qui-quadrado, curvas de dose-resposta e estratificação por coortes temporais:

| Eixo Analítico | Principal Achado | Evidência Estatística | Fator Confundidor / Viés Identificado |
| :--- | :--- | :--- | :--- |
| **1. Tendências Temporais**<br>([`analyses/gabriel`](./analyses/gabriel)) | A taxa de sucesso evoluiu de **0% (2006)** para **100% sustentado (2017–2022)**. | Estabilização em 100% de sucesso concomitante à expansão de escala (de 1 para **43 voos/ano** em 2022). | **Maturação Operacional:** Evolução simultânea de engenharia, processos de qualidade e transição de veículos. |
| **2. Impacto da Reutilização**<br>([`analyses/kaio`](./analyses/kaio)) | Propulsores reutilizados apresentaram taxa de sucesso superior aos novos. | **100,00% de sucesso** em reutilizados ($n=149$, 149/149) vs. **88,37%** em virgens ($n=43$, 38/43) — diferença de **+11,63 p.p.** | **Viés Temporal:** O reuso iniciou-se em 2016, quando a SpaceX já havia superado as falhas iniciais de desenvolvimento. |
| **3. Experiência do Booster**<br>([`analyses/izac`](./analyses/izac)) | Comportamento em **função degrau**, sem evidência de desgaste acumulado (*wear-out*). | **88,37%** no voo de estreia (`reuse_count = 0`, $n=43$) e **100,00% constante** de 1 a 13 reutilizações ($n=149$). | **Viés de Sobrevivência (*Survivorship Bias*):** Apenas propulsores que sobrevivem ao voo inaugural e ao pouso entram na frota reutilizada. |
| **4. Famílias de Foguetes**<br>([`analyses/jonatas`](./analyses/jonatas)) | As falhas históricas concentram-se na geração experimental inicial. | **Falcon 1:** 40,0% ($n=5$) \| **Falcon 9:** 98,88% ($n=178$) \| **Falcon Heavy:** 100,0% ($n=9$). | **Descontinuidade Tecnológica e Assimetria Amostral:** Amostras reduzidas para Falcon 1 ($n=5$) e Falcon Heavy ($n=9$). |

---

### 📈 Destaques Visuais das 4 Dimensões

<div align="center">

#### 1. Evolução Temporal da Taxa de Sucesso (IC 95% — Wilson Score)
![Taxa de Sucesso Anual](./graphs/gabriel_success_rate_per_year.png)

#### 2. Comparação Global e Controle Temporal: Boosters Virgens vs. Reutilizados
| Taxa de Sucesso Global | Estratificação Temporal por Tipo de Booster |
| :---: | :---: |
| ![Sucesso Global Virgem vs Reutilizado](./graphs/kaio_overall_success_rate.png) | ![Distribuição Temporal Virgem vs Reutilizado](./graphs/kaio_temporal_distribution.png) |

#### 3. Curva de Experiência e Dose-Resposta (`reuse_count` de 0 a 13 voos)
| Experiência vs. Taxa de Sucesso | Sucesso por Coorte de Experiência |
| :---: | :---: |
| ![Experiência vs Sucesso](./graphs/izac_experience_vs_success.png) | ![Sucesso por Coorte de Experiência](./graphs/izac_success_by_experience.png) |

#### 4. Confiabilidade por Família de Veículo Lançador
| Taxa de Sucesso por Família | Distribuição Temporal por Família |
| :---: | :---: |
| ![Taxa de Sucesso por Família](./graphs/jonatas_taxa_sucesso_familia.png) | ![Distribuição Temporal por Família](./graphs/jonatas_distribuicao_temporal_lancamentos.png) |

</div>

> 💡 **Galeria completa:** Todas as **13 visualizações em alta resolução** geradas pelo estudo estão catalogadas no diretório [`graphs/`](./graphs/README.md).

---

## ⚠️ Discussão Metodológica: Vieses e Limitações

Um diferencial central deste estudo é a análise crítica das variáveis de confusão (*confounders*) que impedem interpretações causais ingênuas em dados observacionais aeroespaciais:

1. **Viés Temporal (*Temporal Confounding*):** Todas as 5 falhas registradas no dataset ocorreram entre 2006 e 2015 (3 no Falcon 1 e 2 no Falcon 9 em estágio inicial). Quando a reutilização passou a operar comercialmente a partir de 2016, a maturidade da engenharia da SpaceX já havia elevado a confiabilidade de toda a frota.
2. **Viés de Seleção / Sobrevivência (*Survivorship Bias*):** Um booster só pode ser reutilizado se concluir sua primeira missão com êxito, pousar com integridade estrutural e ser aprovado nos testes estáticos de recondicionamento. Assim, o primeiro voo atua como um filtro de mortalidade infantil (*burn-in*): unidades com defeitos latentes são eliminadas antes de integrarem o grupo `is_reused = True`.
3. **Efeito Teto (*Ceiling Effect*) e Assimetria Amostral:** A ausência de falhas a partir de 2017 gera variância nula no grupo reutilizado (100% de sucesso), enquanto a forte concentração amostral no Falcon 9 ($n=178$, 92,7% da base) exige cautela ao generalizar inferências para o Falcon 1 ($n=5$) ou Falcon Heavy ($n=9$).

---

## 🔄 Arquitetura de Dados e Pipeline ETL

O pipeline de engenharia de dados (documentado em [`notebooks/lucas_data_extraction.ipynb`](./notebooks/lucas_data_extraction.ipynb)) consome três endpoints da **SpaceX API v4** com *fallback* automático para snapshots locais em JSON (`data/raw/`), garantindo **100% de reprodutibilidade offline**:

```mermaid
flowchart LR
    subgraph API["SpaceX API v4 (ou Backup Local JSON)"]
        E1["/v4/launches<br/>(205 lançamentos)"]
        E2["/v4/rockets<br/>(4 famílias)"]
        E3["/v4/cores<br/>(83 propulsores)"]
    end

    subgraph ETL["Pipeline ETL (lucas_data_extraction.ipynb)"]
        T1["Join Relacional<br/>(rocket_id & core_id)"]
        T2["Desnormalização por Booster<br/>(Falcon Heavy = 3 cores/voo)"]
        T3["Limpeza e QA<br/>(-23 voos futuros s/ desfecho)"]
    end

    subgraph DATA["Dataset Oficial Congelado"]
        D1[("processed_dataset_v1.csv<br/>192 linhas × 9 colunas<br/>0 nulos | 0 duplicatas")]
    end

    subgraph ANALYSES["Eixos Analíticos & Entregáveis"]
        A1["Análises Individuais<br/>(analyses/*)"]
        A2["Master Notebook<br/>(master_analysis.ipynb)"]
        A3["Relatório LaTeX ABNT & Pôster<br/>(report/ & poster/)"]
    end

    E1 & E2 & E3 --> T1 --> T2 --> T3 --> D1
    D1 --> A1 --> A2 --> A3
```

### 📋 Dicionário de Dados (`data/processed/processed_dataset_v1.csv`)

> **Decisão Arquitetural:** A unidade de observação do dataset é o **propulsor por missão** (*1 linha = 1 booster*), pois `reuse_count` e `is_reused` são atributos físicos do núcleo propulsor (`core_id`), permitindo rastrear individualmente os 3 propulsores acoplados em missões do Falcon Heavy.

| Coluna | Tipo | Nulos | Descrição | Exemplo |
| :--- | :--- | :---: | :--- | :--- |
| `launch_year` | `int64` | 0 | Ano de realização do lançamento (extraído de `launch_date`). | `2021` |
| `launch_name` | `string` | 0 | Nome oficial da missão atribuído pela SpaceX/cliente. | `Transporter-1` |
| `flight_number` | `int64` | 0 | Número sequencial cronológico da missão na história da SpaceX. | `116` |
| `success` | `bool` | 0 | Desfecho primário da missão (`True` = sucesso, `False` = falha). | `True` |
| `rocket_name` | `string` | 0 | Família do veículo lançador (`Falcon 1`, `Falcon 9`, `Falcon Heavy`). | `Falcon 9` |
| `core_id` | `string` | 0 | Identificador único hexadecimal (24 caracteres) do booster na API. | `5e9e28a6f35918c0803b265c` |
| `reuse_count` | `int64` | 0 | Total de reutilizações acumuladas pelo booster (`0` a `13`). | `4` |
| `is_reused` | `bool` | 0 | Indicador binário de reutilização (`reuse_count > 0`). | `True` |
| `launch_date` | `string` | 0 | Timestamp completo do lançamento em UTC (padrão ISO 8601). | `2021-01-24T15:00:00.000Z` |

---

## 📁 Estrutura do Repositório

```text
spacex-reliability-study/
├── analyses/                                  # Análises estatísticas individuais por eixo de pesquisa
│   ├── gabriel/
│   │   ├── temporal_analysis.ipynb            # Série histórica (2006-2022) e IC 95% de Wilson
│   │   ├── yearly_stats.csv                   # Métricas consolidadas por ano
│   │   └── README.md
│   ├── kaio/
│   │   ├── kaio_analysis.ipynb                # Virgens vs. Reutilizados, Fisher Exact e controle temporal
│   │   └── README.md
│   ├── izac/
│   │   ├── experience_analysis.ipynb          # Curva de experiência (0-13 voos) e regressão logística
│   │   ├── experience_stats.csv               # Estatísticas por faixa de experiência
│   │   └── README.md
│   └── jonatas/
│       ├── rocket_family_analysis.ipynb       # Comparação Falcon 1 vs. Falcon 9 vs. Falcon Heavy
│       ├── rocket_stats.csv                   # Estatísticas por família de foguete
│       └── README.md
├── data/
│   ├── raw/                                   # Snapshots JSON brutos da SpaceX API v4 (launches, rockets, cores)
│   ├── processed/
│   │   ├── processed_dataset_v1.csv           # ⭐ Dataset oficial validado (192 linhas × 9 colunas)
│   │   └── README.md                          # Guia de versionamento e QA do dataset
│   ├── kaio_reusability_stats.csv             # Tabela síntese: desempenho virgem vs. reutilizado
│   └── kaio_reusability_yearly_stats.csv      # Tabela síntese: estratificação anual de reuso
├── docs/                                      # Governança, planos de análise e relatórios de qualidade
│   ├── project-plan.md                        # Plano diretor de governança (33 seções)
│   ├── ROADMAP.md                             # Roadmap das fases de Engenharia de Dados e Estatística
│   ├── MILESTONE_v1_COMPLETE.md               # Marco de entrega e auditoria do Dataset v1.0
│   ├── api-validation.md                      # Documentação técnica dos endpoints da SpaceX API v4
│   ├── data_dictionary.md                     # Dicionário de dados detalhado
│   ├── data_quality_report.md                 # Relatório de auditoria de qualidade de dados (QA)
│   └── ANALYSIS_[GABRIEL|KAIO|IZAC|JONATAS].md# Guias metodológicos de cada analista
├── graphs/                                    # 13 gráficos finais exportados em alta resolução (.png)
├── notebooks/
│   ├── lucas_data_extraction.ipynb            # Pipeline ETL completo (Extração, Transformação e Limpeza)
│   └── master_analysis.ipynb                  # ⭐ Notebook Mestre integrando todas as análises e conclusões
├── poster/
│   ├── poster_content.md                      # Texto científico estruturado para o banner acadêmico
│   └── README.md
├── report/                                    # Relatório acadêmico final em LaTeX (padrão ABNT / abntex2)
│   ├── main.tex                               # Arquivo mestre LaTeX
│   ├── references.bib                         # Referências bibliográficas BibTeX
│   └── sections/                              # Capítulos: Introdução, Metodologia, Resultados, Discussão e Conclusão
├── requirements.txt                           # Dependências Python para execução completa do projeto
├── LICENSE                                    # Licença MIT
└── README.md                                  # Documentação principal do repositório
```

---

## 🚀 Como Executar o Projeto

Você pode explorar e executar o projeto de **três formas**: diretamente na nuvem via **Google Colab** (sem instalar nada), localmente via **Jupyter Notebook / VS Code**, ou compilando o **Relatório Técnico em LaTeX**.

### Opção 1: Execução Instantânea no Google Colab (1 Clique)
Clique no botão abaixo para abrir o **Notebook Mestre (`master_analysis.ipynb`)** diretamente no Google Colab. A primeira célula configura automaticamente o repositório e carrega o dataset e os gráficos:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaioribeiiro/spacex-reliability-study/blob/main/notebooks/master_analysis.ipynb)

---

### Opção 2: Execução Local (Windows, Linux ou macOS)

#### 1. Clonar o Repositório
```bash
git clone https://github.com/kaioribeiiro/spacex-reliability-study.git
cd spacex-reliability-study
```

#### 2. Criar e Ativar o Ambiente Virtual
```powershell
# Criar ambiente virtual
python -m venv .venv

# Ativar no Windows (PowerShell):
.\.venv\Scripts\Activate.ps1

# Ativar no Windows (CMD):
.\.venv\Scripts\activate.bat

# Ativar no Linux / macOS:
source .venv/bin/activate
```

#### 3. Instalar as Dependências
```bash
pip install -r requirements.txt
```

#### 4. Executar os Notebooks
Você pode abrir os notebooks diretamente no **VS Code** (com a extensão *Jupyter*) ou iniciar o servidor **Jupyter Notebook** no navegador:

```bash
# Abrir o Notebook Mestre Consolidado (Recomendado para visualizar todo o estudo):
jupyter notebook notebooks/master_analysis.ipynb

# Ou executar o pipeline ETL de extração e limpeza de dados:
jupyter notebook notebooks/lucas_data_extraction.ipynb
```

Para explorar os cálculos detalhados de cada vertente, abra qualquer um dos notebooks individuais em `analyses/`:
- `analyses/gabriel/temporal_analysis.ipynb`
- `analyses/kaio/kaio_analysis.ipynb`
- `analyses/izac/experience_analysis.ipynb`
- `analyses/jonatas/rocket_family_analysis.ipynb`

---

### Opção 3: Compilar o Relatório Acadêmico em LaTeX (`report/main.tex`)
Caso deseje gerar o PDF do relatório final no padrão **ABNT (`abntex2`)**:
```bash
cd report
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```
*(Também pode ser importado diretamente no [Overleaf](https://www.overleaf.com/) seguindo as instruções em [`report/README.md`](./report/README.md)).*

---

## 🛠️ Stack Tecnológica

* **Linguagem:** Python 3.10+
* **Engenharia e Manipulação de Dados:** `pandas`, `numpy`, `requests` (SpaceX REST API v4 + fallback JSON)
* **Inferência e Modelagem Estatística:** `scipy.stats` (Teste Exato de Fisher, Qui-Quadrado, Correlação, Wilson Score IC 95%), `statsmodels` (Intervalos de Proporção Binomial e Regressão Logística)
* **Visualização de Dados:** `matplotlib`, `seaborn`
* **Ambiente Interativo e Documentação Científica:** Jupyter Notebook, LaTeX (`abntex2`), Markdown

---

## 👥 Equipe e Contexto Acadêmico

Trabalho desenvolvido como projeto de pesquisa aplicada para a disciplina de **Estatística** na **Jala University**, sob orientação do **Prof. Roberto Carlos Rodriguez**.

| Integrante | Papel no Projeto | Foco Analítico / Entregável Principal |
| :--- | :--- | :--- |
| **Lucas Gabriel Rocha Ferreira** | Engenharia de Dados & Líder de Projeto | Pipeline ETL ([`lucas_data_extraction.ipynb`](./notebooks/lucas_data_extraction.ipynb)), QA do Dataset v1.0 e Integração ([`master_analysis.ipynb`](./notebooks/master_analysis.ipynb)) |
| **Kaio Ribeiro de Sousa** | Analista Estatístico | Impacto da Reutilização e Controle Temporal ([`analyses/kaio/`](./analyses/kaio/)) |
| **Gabriel Matheus de Souza Garcia** | Analista Estatístico | Tendências Temporais e Crescimento Operacional ([`analyses/gabriel/`](./analyses/gabriel/)) |
| **Izac Regis de Souza** | Analista Estatístico | Curva de Experiência e Desgaste de Propulsores ([`analyses/izac/`](./analyses/izac/)) |
| **Jônatas Pereira** | Analista Estatístico | Comparação entre Famílias de Foguetes ([`analyses/jonatas/`](./analyses/jonatas/)) |

---

## 📄 Licença

Este projeto é distribuído sob a licença **MIT**. Consulte o arquivo [`LICENSE`](./LICENSE) para mais informações.
