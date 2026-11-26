# Análise 4 — Comparação entre Famílias de Foguetes

**Analista Responsável:** Jônatas Pereira  
**Guia Metodológico:** [`../../docs/ANALYSIS_JONATAS.md`](../../docs/ANALYSIS_JONATAS.md)

---

## 🎯 Objetivo da Análise
Comparar o desempenho e a confiabilidade operacional entre as três famílias de veículos lançadores presentes no dataset (**Falcon 1**, **Falcon 9** e **Falcon Heavy**), isolando o efeito da evolução de engenharia de hardware em relação à maturidade operacional da SpaceX.

## 📂 Artefatos do Diretório

| Arquivo | Descrição |
| :--- | :--- |
| [`rocket_family_analysis.ipynb`](./rocket_family_analysis.ipynb) | Notebook Jupyter com testes qui-quadrado/exato de Fisher, intervalos de confiança por família e distribuição temporal. |
| [`rocket_stats.csv`](./rocket_stats.csv) | Tabela resumo com volume de lançamentos, sucessos, falhas e intervalos de confiança por família de foguete. |

## 📈 Visualizações Geradas (em [`../../graphs/`](../../graphs/))
- `jonatas_taxa_sucesso_familia.png` — Comparativo de taxa de sucesso entre Falcon 1 (40,0%), Falcon 9 (98,9%) e Falcon Heavy (100,0%).
- `jonatas_distribuicao_temporal_lancamentos.png` — Distribuição temporal dos lançamentos por família de veículo.
- `jonatas_evolucao_temporal_sucesso.png` — Evolução histórica de confiabilidade segmentada por arquitetura de foguete.
