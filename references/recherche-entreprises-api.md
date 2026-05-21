# API Recherche d'entreprises — Reference

> Load this file when you need the full filter list and call patterns. Sourced from [recherche-entreprises.api.gouv.fr/docs/](https://recherche-entreprises.api.gouv.fr/docs/).

## Endpoints

| Endpoint | Purpose |
|---|---|
| `GET /search` | Textual + filtered search (the main one) |
| `GET /near_point?lat=&long=&radius=` | Geo radius search |

Base URL : `https://recherche-entreprises.api.gouv.fr`

## Auth

**None.** Public, free.

## Rate limit

- **7 req/s per IP**
- 30 req/s per ASN (matter for cloud public IPs)
- Always include a `User-Agent` header: `User-Agent: data-gouv-bys/0.1 (contact@example.com)`
- 429 returns include `Retry-After` header — respect it

## Total results ceiling

⚠️ **`total_results` is capped at 10 000.** When the actual matching set is larger, the API returns `10000` and `total_pages: 1000` (1000 × 10 per_page). For TAM/SAM bigger than 10K:

- Narrow the filters and aggregate sub-queries (e.g. per département, then sum)
- For very large markets (whole France, broad section), trust the cap as a "10000+" floor and document it as such in the market-size report
- For exact counts on big markets, use the SIRENE bulk dataset on data.gouv (downloadable CSV/Parquet)

## Search modes

`/search?q=<query>` has two behaviors:

- If `q` is exactly 9 or 14 digits → direct SIREN / SIRET lookup; **all other filters silently ignored**
- Otherwise → textual search on dénomination / adresse / dirigeants + filters

## Key filters for BYS targeting

### Activity (NAF / APE)

| Filter | Example | Notes |
|---|---|---|
| `activite_principale` | `62.01Z,28.15Z` | Exact NAF code(s), comma-separated. Filters on legal unit only |
| `section_activite_principale` | `J,M` | Section letters A-U (broader than NAF) |

NAF sections quick ref:
- `A` Agriculture, sylviculture, pêche
- `B` Industries extractives
- `C` Industrie manufacturière
- `D` Énergie
- `E` Eau, déchets
- `F` Construction
- `G` Commerce, réparation automobile
- `H` Transport, entreposage
- `I` Hébergement, restauration
- `J` **Information et communication** (tech, médias, télécoms)
- `K` Activités financières et d'assurance
- `L` Immobilier
- `M` **Activités spécialisées, scientifiques et techniques** (conseil, R&D, ingénierie)
- `N` Services administratifs et soutien
- `O` Administration publique
- `P` Enseignement
- `Q` Santé humaine et action sociale
- `R` Arts, spectacles, loisirs
- `S` Autres services
- `T` Ménages employeurs
- `U` Activités extra-territoriales

### Headcount

| Filter | Example | Notes |
|---|---|---|
| `tranche_effectif_salarie` | `NN,00,01` | INSEE codes — see `references/tranches-effectif.md` |

### Category

| Filter | Values |
|---|---|
| `categorie_entreprise` | `PME`, `ETI`, `GE` |

### Geo

| Filter | Example |
|---|---|
| `code_postal` | `75001,75002` |
| `code_commune` | `75056` (Paris) |
| `departement` | `75,92,93,94` |
| `region` | `11` (Île-de-France) |
| `epci` | `200054781` (Métropole du Grand Paris) |

### Status

| Filter | Values |
|---|---|
| `etat_administratif` | `A` (active) — **always use this in outbound** ; `C` (cessée) |

### Financials

| Filter | Example |
|---|---|
| `ca_min` / `ca_max` | `1000000` / `20000000` |
| `resultat_net_min` / `resultat_net_max` | `100000` |

### Specific labels (BYS-useful)

| Filter | Why |
|---|---|
| `est_qualiopi=true` | Organisme de formation certifié |
| `est_rge=true` | BTP éco-responsable |
| `est_ess=true` | Économie sociale et solidaire |
| `est_organisme_formation=true` | Toutes les OF |
| `est_societe_mission=true` | Sociétés à mission |
| `est_patrimoine_vivant=true` | Entreprise du Patrimoine Vivant |
| `est_bio=true` | Certifié agence bio |
| `est_association=true` | Filtrer sur les associations |
| `est_entrepreneur_individuel=true` | Filtrer sur les EI |
| `convention_collective_renseignee=true` | A au moins une CC renseignée |
| `est_administration=true` | Administrations publiques |

### Dirigeants

| Filter | Example |
|---|---|
| `nom_personne` | `Dupont` |
| `prenoms_personne` | `Marie` |
| `date_naissance_personne_min` / `_max` | `1960-01-01` / `1990-01-01` |
| `type_personne` | `dirigeant` ou `elu` |

### Output control

| Filter | Notes |
|---|---|
| `per_page` | Max 25 |
| `page` | Default 1 |
| `minimal` | `true` to exclude secondary fields |
| `include` | When `minimal=true`, comma-separated subset to include: `siege,complements,dirigeants,finances,matching_etablissements,score` |
| `sort_by_size` | `true` to sort by number of établissements |

## Response shape (200)

```json
{
  "results": [
    {
      "siren": "356000000",
      "nom_complet": "la poste",
      "nom_raison_sociale": "LA POSTE",
      "nombre_etablissements": 12734,
      "siege": {
        "siret": "...",
        "activite_principale": "53.10Z",
        "tranche_effectif_salarie": "53",
        "adresse": "...",
        "code_postal": "75015",
        "libelle_commune": "PARIS 15",
        "departement": "75",
        "region": "11",
        "latitude": "48.83002",
        "longitude": "2.275688"
      },
      "activite_principale": "53.10Z",
      "categorie_entreprise": "GE",
      "tranche_effectif_salarie": "53",
      "etat_administratif": "A",
      "dirigeants": [
        {
          "nom": "Dupont",
          "prenoms": "John",
          "qualite": "Directeur général",
          "type_dirigeant": "personne physique"
        }
      ],
      "finances": {
        "annee_existence1": {"ca": 0, "resultat_net": 0}
      }
    }
  ],
  "total_results": 1,
  "page": 1,
  "per_page": 10,
  "total_pages": 1
}
```

## Patterns

### Count only (for TAM/SAM)

```bash
curl -s "https://recherche-entreprises.api.gouv.fr/search?activite_principale=62.01Z&per_page=1" -H "User-Agent: data-gouv-bys/0.1" | jq '.total_results'
```

### Fetch 25 minimal records

```bash
curl -s "https://recherche-entreprises.api.gouv.fr/search?activite_principale=62.01Z&departement=75&tranche_effectif_salarie=21,22&per_page=25&minimal=true&include=siege,dirigeants" -H "User-Agent: data-gouv-bys/0.1"
```

### Direct SIREN lookup

```bash
curl -s "https://recherche-entreprises.api.gouv.fr/search?q=552120222" -H "User-Agent: data-gouv-bys/0.1"
```

### Geo radius (1km around a point)

```bash
curl -s "https://recherche-entreprises.api.gouv.fr/near_point?lat=48.864716&long=2.349014&radius=1&section_activite_principale=J" -H "User-Agent: data-gouv-bys/0.1"
```

## Data NOT in this API

- Predecessors / successors of établissements
- Non-diffusibles (entreprises ayant exercé leur droit d'opposition INSEE)
- Refus d'immatriculation RCS

For these, use the API Entreprise (auth required) or bulk Sirene downloads.

## Source dataset on data.gouv

[Données des entreprises utilisées dans l'annuaire des entreprises](https://www.data.gouv.fr/fr/datasets/donnees-des-entreprises-utilisees-dans-lannuaire-des-entreprises/)
