# Análise 1 — Tendências Temporais (2006–2022)

**Analista Responsável:** Gabriel Matheus de Souza Garcia  
**Guia Metodológico:** [`../../docs/ANALYSIS_GABRIEL.md`](../../docs/ANALYSIS_GABRIEL.md)

---

## 🎯 Objetivo da Análise
Investigar a evolução histórica da confiabilidade operacional e da cadência de lançamentos da SpaceX entre 2006 e 2022, avaliando intervalos de confiança binomiais (*Wilson Score*, IC 95%) e o impacto da transição geracional de veículos (Falcon 1 → Falcon 9 → Falcon Heavy).

## 📂 Artefatos do Diretório

| Arquivo | Descrição |
| :--- | :--- |
| [`temporal_analysis.ipynb`](./temporal_analysis.ipynb) | Notebook Jupyter completo com estatística descritiva, intervalos de confiança e geração de séries temporais. |
| [`yearly_stats.csv`](./yearly_stats.csv) | Tabela consolidada com métricas anuais de lançamentos, sucessos, taxa de reuso e limites do IC 95%. |

## 📈 Visualizações Geradas (em [`../../graphs/`](../../graphs/))
- `gabriel_success_rate_per_year.png` — Evolução anual da taxa de sucesso com IC 95%.
- `gabriel_launches_per_year.png` — Crescimento do volume operacional anual.
- `gabriel_reuse_rate_per_year.png` — Curva de adoção de boosters reutilizados ao longo do tempo.
- `gabriel_rocket_mix_per_year.png` — Composição da frota ativa por ano.
