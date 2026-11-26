# Análise 2 — Impacto da Reutilização na Confiabilidade

**Analista Responsável:** Kaio Ribeiro de Sousa  
**Guia Metodológico:** [`../../docs/ANALYSIS_KAIO.md`](../../docs/ANALYSIS_KAIO.md)

---

## 🎯 Objetivo da Análise
Avaliar diretamente se propulsores reutilizados (`is_reused = True`) apresentam degradação de confiabilidade em relação aos propulsores virgens (`is_reused = False`), aplicando teste exato de Fisher, intervalos de confiança de Wilson (95%), análise de dose-resposta e controle de viés temporal por coorte anual.

## 📂 Artefatos do Diretório

| Arquivo | Descrição |
| :--- | :--- |
| [`kaio_analysis.ipynb`](./kaio_analysis.ipynb) | Notebook Jupyter com tabulação cruzada, testes de hipóteses, estratificação temporal e avaliação de *confounders*. |
| [`../../data/kaio_reusability_stats.csv`](../../data/kaio_reusability_stats.csv) | Resumo estatístico comparativo entre boosters virgens ($n=43$) e reutilizados ($n=149$). |
| [`../../data/kaio_reusability_yearly_stats.csv`](../../data/kaio_reusability_yearly_stats.csv) | Estratificação anual comparando o desempenho de boosters novos vs. reutilizados. |

## 📈 Visualizações Geradas (em [`../../graphs/`](../../graphs/))
- `kaio_overall_success_rate.png` — Comparação global de confiabilidade: Virgens (88,37%) vs. Reutilizados (100,00%).
- `kaio_temporal_distribution.png` — Controle temporal da taxa de sucesso por categoria de propulsor.
- `kaio_dose_response.png` — Taxa de sucesso em função do número acumulado de reutilizações (`reuse_count`).
