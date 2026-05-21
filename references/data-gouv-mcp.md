# data.gouv MCP — Tool reference

> Load this file when you need the exhaustive list of MCP tools and their parameters.

## Endpoint

- **URL** : `https://mcp.data.gouv.fr/mcp` (public instance — no auth)
- **Transport** : HTTP (JSON-RPC)
- **Health** : `GET /health`

## Install in Claude Code

```bash
claude mcp add --transport http datagouv https://mcp.data.gouv.fr/mcp
```

## Tools (read-only)

### Dataset tools

| Tool | Purpose | Required params |
|---|---|---|
| `search_datasets` | Find datasets by keywords | `query` |
| `search_organizations` | Find publishing organizations | (filters) |
| `get_dataset_info` | Full metadata for a dataset | `dataset_id` |
| `list_dataset_resources` | All files in a dataset | `dataset_id` |
| `get_resource_info` | Resource details (format, size, Tabular API availability) | `resource_id` |
| `query_resource_data` | **Fetch rows from a resource via Tabular API** | `resource_id` (+ optional pagination) |

### Third-party API tools (dataservices)

| Tool | Purpose | Required params |
|---|---|---|
| `search_dataservices` | Find catalogued APIs (e.g. API Sirene, API Entreprise) | `query` |
| `get_dataservice_info` | Metadata for a specific API | `dataservice_id` |
| `get_dataservice_openapi_spec` | Full OpenAPI spec of an API | `dataservice_id` |

### Metrics

| Tool | Purpose | Required params |
|---|---|---|
| `get_metrics` | Visit / download stats | `dataset_id` OR `resource_id` |

## Common parameters

- `page` (default 1)
- `page_size` (max 100 for search, max 200 for `query_resource_data`)

## What this MCP is NOT good at

The official MCP wraps the **data.gouv catalogue** (datasets, resources, dataservices, metrics). It is **not a company search engine**.

For actual company search (SIREN, NAF, tranche d'effectif, département), use the **API Recherche d'entreprises** directly via `curl` / `fetch`. See `references/recherche-entreprises-api.md`.

## Useful datasets for BYS targeting

Search these via `search_datasets`:

| Dataset query | Why |
|---|---|
| `sirene` | Base Sirene des entreprises et de leurs établissements (the canonical company DB) |
| `annuaire-entreprises` | Annuaire des entreprises (enriched view used by the search API) |
| `egapro` | Index égalité H/F (signal for compliance-driven outbound) |
| `qualiopi` | Certifications Qualiopi (orgs de formation) |
| `rge` | Reconnu Garant de l'Environnement (BTP éco) |
| `liens-financiers` | Liens capitalistiques (groupes / filiales) |
| `bilans-financiers` | Bilans des entreprises (CA, résultat net) |
| `revenus-fiscaux-communes` | Revenus médians par commune (signal géographique B2C-adjacent) |

## Useful dataservices

| Dataservice query | Why |
|---|---|
| `recherche entreprises` | API Recherche d'entreprises — celle qu'on utilise pour le ciblage |
| `api entreprise` | API Entreprise (authentification stricte, données enrichies) |
| `api sirene` | API Sirene INSEE (token requis) |
| `marches publics` | Données des marchés publics (signal d'achat public) |

## Typical workflow via MCP

```
1. search_datasets(query="sirene") → identify the dataset
2. list_dataset_resources(dataset_id="...") → find the right CSV/JSON
3. get_resource_info(resource_id="...") → confirm Tabular API is available
4. query_resource_data(resource_id="...", page=1, page_size=200) → fetch rows
```

## Rate limiting

The MCP itself doesn't publish strict limits, but the underlying `api.data.gouv.fr` is shared infrastructure. Don't bombard it. For high-volume needs, use bulk dataset downloads instead of paginating through `query_resource_data`.
