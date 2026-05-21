# Geographic filters — Reference

> French régions, départements, and EPCI codes used in the API Recherche d'entreprises.

## Régions (code à 2 chiffres)

| Code | Région |
|---|---|
| 01 | Guadeloupe |
| 02 | Martinique |
| 03 | Guyane |
| 04 | La Réunion |
| 06 | Mayotte |
| 11 | **Île-de-France** |
| 24 | Centre-Val de Loire |
| 27 | Bourgogne-Franche-Comté |
| 28 | Normandie |
| 32 | **Hauts-de-France** |
| 44 | **Grand Est** |
| 52 | **Pays de la Loire** |
| 53 | **Bretagne** |
| 75 | **Nouvelle-Aquitaine** |
| 76 | **Occitanie** |
| 84 | **Auvergne-Rhône-Alpes** |
| 93 | **Provence-Alpes-Côte d'Azur** |
| 94 | Corse |

## Régions → départements (mainland only)

### 11 — Île-de-France
`75 (Paris), 77 (Seine-et-Marne), 78 (Yvelines), 91 (Essonne), 92 (Hauts-de-Seine), 93 (Seine-Saint-Denis), 94 (Val-de-Marne), 95 (Val-d'Oise)`

### 84 — Auvergne-Rhône-Alpes
`01, 03, 07, 15, 26, 38, 42, 43, 63, 69, 73, 74`

### 93 — Provence-Alpes-Côte d'Azur (PACA)
`04, 05, 06, 13, 83, 84`

### 76 — Occitanie
`09, 11, 12, 30, 31, 32, 34, 46, 48, 65, 66, 81, 82`

### 75 — Nouvelle-Aquitaine
`16, 17, 19, 23, 24, 33, 40, 47, 64, 79, 86, 87`

### 44 — Grand Est
`08, 10, 51, 52, 54, 55, 57, 67, 68, 88`

### 32 — Hauts-de-France
`02, 59, 60, 62, 80`

### 53 — Bretagne
`22, 29, 35, 56`

### 52 — Pays de la Loire
`44, 49, 53, 72, 85`

### 28 — Normandie
`14, 27, 50, 61, 76`

### 27 — Bourgogne-Franche-Comté
`21, 25, 39, 58, 70, 71, 89, 90`

### 24 — Centre-Val de Loire
`18, 28, 36, 37, 41, 45`

### 94 — Corse
`2A (Corse-du-Sud), 2B (Haute-Corse)`

## Métropoles utiles (EPCI codes)

| Code EPCI | Métropole |
|---|---|
| 200054781 | Métropole du Grand Paris |
| 200046977 | Métropole de Lyon |
| 200054807 | Métropole Aix-Marseille-Provence |
| 200070803 | Métropole Européenne de Lille |
| 200017341 | Toulouse Métropole |
| 200067205 | Bordeaux Métropole |
| 200030195 | Nantes Métropole |
| 200067551 | Eurométropole de Strasbourg |
| 200071769 | Rennes Métropole |
| 200040434 | Grenoble-Alpes-Métropole |
| 200054757 | Métropole Nice Côte d'Azur |
| 200054120 | Montpellier Méditerranée Métropole |
| 243300316 | Métropole Rouen Normandie |

## DOM-TOM départements

| Code | Département |
|---|---|
| 971 | Guadeloupe |
| 972 | Martinique |
| 973 | Guyane |
| 974 | La Réunion |
| 976 | Mayotte |

## Common groupings (ready-to-paste `departement` filter values)

| Cible | Filter |
|---|---|
| Île-de-France | `75,77,78,91,92,93,94,95` |
| Île-de-France core (75/92) | `75,92` |
| Lyon métropole | `69` |
| Marseille / PACA | `13,83` |
| Grand Sud | `31,33,34,69,13` |
| Grand Ouest | `35,44,49,33,72` |
| Région parisienne + Lyon | `75,77,78,91,92,93,94,95,69` |
| France hexagonale | (omit the filter — default is FR) |

## Where to look up

- Documentation Insee : https://www.insee.fr/fr/information/6051727
- Liste EPCI : https://www.insee.fr/fr/information/2510634
- Codes communes : https://www.insee.fr/fr/information/8377162
