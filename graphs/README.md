# 📊 Galeria de Gráficos e Visualizações

Este diretório armazena todas as visualizações finais de alta resolução (`.png`) exportadas pelos notebooks analíticos do projeto e utilizadas tanto no relatório técnico em LaTeX quanto no pôster científico.

---

## 🗂️ Catálogo de Figuras

### 1. Eixo Temporal (`analyses/gabriel/`)
| Arquivo | Descrição |
| :--- | :--- |
| [`gabriel_launches_per_year.png`](./gabriel_launches_per_year.png) | Volume anual de lançamentos executados pela SpaceX (2006–2022). |
| [`gabriel_success_rate_per_year.png`](./gabriel_success_rate_per_year.png) | Série histórica da taxa de sucesso anual com intervalo de confiança de 95% (*Wilson Score*). |
| [`gabriel_reuse_rate_per_year.png`](./gabriel_reuse_rate_per_year.png) | Proporção anual de propulsores reutilizados em relação ao total de voos. |
| [`gabriel_rocket_mix_per_year.png`](./gabriel_rocket_mix_per_year.png) | Transição e participação das famílias de foguetes por ano. |

### 2. Impacto da Reutilização (`analyses/kaio/`)
| Arquivo | Descrição |
| :--- | :--- |
| [`kaio_overall_success_rate.png`](./kaio_overall_success_rate.png) | Taxa de sucesso global comparada entre boosters virgens (88,37%) e reutilizados (100,00%). |
| [`kaio_temporal_distribution.png`](./kaio_temporal_distribution.png) | Desempenho anual estratificado por condição do propulsor (novo vs. reutilizado). |
| [`kaio_dose_response.png`](./kaio_dose_response.png) | Curva dose-resposta da taxa de sucesso por contagem de reutilizações (`reuse_count`). |

### 3. Experiência do Propulsor (`analyses/izac/`)
| Arquivo | Descrição |
| :--- | :--- |
| [`izac_experience_vs_success.png`](./izac_experience_vs_success.png) | Comportamento em função degrau da confiabilidade ao longo de 0 a 13 voos anteriores. |
| [`izac_success_by_experience.png`](./izac_success_by_experience.png) | Taxa de sucesso agrupada por faixas de experiência (Novatos, Intermediários, Experientes e Veteranos). |
| [`izac_reuse_distribution.png`](./izac_reuse_distribution.png) | Histograma e distribuição da experiência acumulada dos boosters analisados. |

### 4. Famílias de Foguetes (`analyses/jonatas/`)
| Arquivo | Descrição |
| :--- | :--- |
| [`jonatas_taxa_sucesso_familia.png`](./jonatas_taxa_sucesso_familia.png) | Comparação de confiabilidade entre Falcon 1, Falcon 9 e Falcon Heavy. |
| [`jonatas_distribuicao_temporal_lancamentos.png`](./jonatas_distribuicao_temporal_lancamentos.png) | Volume de voos por família de foguete ao longo dos anos. |
| [`jonatas_evolucao_temporal_sucesso.png`](./jonatas_evolucao_temporal_sucesso.png) | Trajetória da taxa de sucesso anual discriminada por família de veículo. |
