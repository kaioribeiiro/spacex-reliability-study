# Dataset Oficial — `processed_dataset_v1.csv` ⭐

**Status**: 🟢 **APPROVED FOR RELEASE**  
**Records**: 192 rows × 9 columns  
**Quality**: 100% complete (0 null values, 0 duplicates)  

---

## O que é?
Versão congelada, auditada e oficialmente aprovada do dataset SpaceX para análise estatística. Esta é a fonte única de verdade (*Single Source of Truth*) utilizada em todos os notebooks analíticos, no relatório final em LaTeX e no pôster científico.

### QA Status
```text
✅ 192 linhas (observações de boosters por missão)
✅ 0 valores nulos
✅ 0 duplicatas
✅ Schema e tipos validados
✅ Multi-booster validado (Falcon Heavy = 3 linhas por lançamento)
```

### Síntese Estatística
| Categoria de Booster | Registros ($n$) | Sucessos | Taxa de Sucesso |
| :--- | :---: | :---: | :---: |
| **Virgem (`is_reused = False`)** | 43 | 38 | 88,37% |
| **Reutilizado (`is_reused = True`)** | 149 | 149 | 100,00% |
| **Total Global** | **192** | **187** | **97,40%** |

---

## Instruções de Uso

```python
import pandas as pd

df = pd.read_csv('data/processed/processed_dataset_v1.csv')
```

---

## Schema

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `launch_year` | `int64` | 0 | Year of launch (2006–2022) |
| `launch_name` | `object` | 0 | Official mission name |
| `flight_number` | `int64` | 0 | Sequential mission number |
| `success` | `bool` | 0 | Mission primary outcome (`True`/`False`) |
| `rocket_name` | `object` | 0 | Rocket family (`Falcon 1` / `Falcon 9` / `Falcon Heavy`) |
| `core_id` | `object` | 0 | Unique 24-char hex booster ID |
| `reuse_count` | `int64` | 0 | Cumulative reuse count of the booster core (`0`–`13`) |
| `is_reused` | `bool` | 0 | Whether booster belongs to reused cohort (`reuse_count > 0`) |
| `launch_date` | `object` | 0 | ISO 8601 timestamp (UTC) |
