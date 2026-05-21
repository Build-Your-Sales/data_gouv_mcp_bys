# Tranches d'effectif salarié — INSEE codes

> Used in the `tranche_effectif_salarie` filter of the API Recherche d'entreprises and in the SIRENE base.

## Codes

| Code | Tranche |
|---|---|
| `NN` | Unités non employeuses (pas de salarié dans l'année) ou inconnu |
| `00` | 0 salarié (n'ayant pas employé de salarié au cours de l'année et présent au 31/12) |
| `01` | 1 ou 2 salariés |
| `02` | 3 à 5 salariés |
| `03` | 6 à 9 salariés |
| `11` | 10 à 19 salariés |
| `12` | 20 à 49 salariés |
| `21` | 50 à 99 salariés |
| `22` | 100 à 199 salariés |
| `31` | 200 à 249 salariés |
| `32` | 250 à 499 salariés |
| `41` | 500 à 999 salariés |
| `42` | 1 000 à 1 999 salariés |
| `51` | 2 000 à 4 999 salariés |
| `52` | 5 000 à 9 999 salariés |
| `53` | 10 000 salariés et plus |

## Useful BYS groupings

| Common label | Codes |
|---|---|
| **TPE (1-9)** | `01,02,03` |
| **Petite PME (10-49)** | `11,12` |
| **PME (50-249)** | `21,22,31` |
| **ETI sweet spot (250-999)** | `32,41` |
| **GE (1000+)** | `42,51,52,53` |
| **Mid-market (50-999)** | `21,22,31,32,41` |
| **Scale-up tech sweet spot** | `11,12,21,22` |

## INSEE category (separate but related)

| `categorie_entreprise` | Headcount roughly |
|---|---|
| `PME` | < 250 salariés AND CA < 50M€ AND total bilan < 43M€ |
| `ETI` | 250-4999 salariés OR fits other thresholds |
| `GE` | 5000+ salariés OR fits other thresholds |

Note : the category is computed by INSEE on a multi-year horizon, so it's slightly different from the headcount tranche.
