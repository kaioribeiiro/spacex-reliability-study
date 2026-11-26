# Análise 3 — Curva de Experiência e Desgaste de Propulsores

**Analista Responsável:** Izac Regis de Souza  
**Guia Metodológico:** [`../../docs/ANALYSIS_IZAC.md`](../../docs/ANALYSIS_IZAC.md)

---

## 🎯 Objetivo da Análise
Investigar a relação entre o número de voos acumulados de um propulsor (`reuse_count`, de 0 a 13 voos) e a probabilidade de sucesso da missão, verificando a existência de fadiga mecânica (*wear-out effect*), efeito teto (*ceiling effect*) e viés de sobrevivência (*survivorship bias*).

## 📂 Artefatos do Diretório

| Arquivo | Descrição |
| :--- | :--- |
| [`experience_analysis.ipynb`](./experience_analysis.ipynb) | Notebook Jupyter com análise de correlação, regressão logística, agrupamento por coortes de experiência e testes estatísticos. |
| [`experience_stats.csv`](./experience_stats.csv) | Estatísticas consolidadas por faixa de experiência (Novatos, Intermediários, Experientes e Veteranos). |

## 📈 Visualizações Geradas (em [`../../graphs/`](../../graphs/))
- `izac_experience_vs_success.png` — Curva de experiência do propulsor vs. taxa de sucesso operacional.
- `izac_success_by_experience.png` — Comparativo de confiabilidade entre coortes de experiência.
- `izac_reuse_distribution.png` — Distribuição de frequência do número de reutilizações na frota.
