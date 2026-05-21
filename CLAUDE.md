# CLAUDE.md — data-gouv-bys

> Project-level instructions for Claude Code when operating inside this plugin.

## What this repo is

A Claude Code plugin that wraps the **data.gouv MCP** (and the public **API Recherche d'entreprises**) with the **Build Your Sales (BYS)** targeting methodology. It produces:

- A validated ICP (CAB-P matrix)
- 10 ciblages (micro-campaigns of 30-50 leads each)
- TAM / SAM / SOM market sizing on French companies
- A clean handoff to the [BYS outbound engine](https://github.com/Build-Your-Sales/copy_bys_claude_outbound_engine) for enrichment + Lemlist sequences

## Data sources used by the skills

| Source | Purpose | Auth |
|---|---|---|
| MCP `https://mcp.data.gouv.fr/mcp` | Catalogue discovery, dataset metadata, tabular API rows | None |
| API `https://recherche-entreprises.api.gouv.fr/search` | French company search by NAF + region + headcount + CA | None |
| API `https://recherche-entreprises.api.gouv.fr/near_point` | Geo radius search | None |

The official data.gouv MCP exposes the **catalogue** (datasets, resources, metrics). It does NOT directly search companies — for that, the skills use the public REST API `recherche-entreprises.api.gouv.fr` which is purpose-built and rate-limited at 7 req/s per IP.

## Skill routing

Six skills, intended to flow in this order for the BYS path:

```
data-gouv-bys (router)
   ↓
setup → ciblage → market-size → handoff-outbound
                       ↑
                 datagouv-apis  (lower-level, vendored from datagouv/datagouv-skill)
```

- `/data-gouv-bys:data-gouv-bys` — entry point, explains the toolkit, routes to the right skill
- `/data-gouv-bys:setup` — connect the MCP, check the public API, create the client folder
- `/data-gouv-bys:ciblage` — Discovery → CAB-P → 10 ciblages (BYS methodology)
- `/data-gouv-bys:market-size` — TAM/SAM/SOM via NAF × région × tranche d'effectif
- `/data-gouv-bys:handoff-outbound` — export the brief + leads + push to the outbound engine repo
- `/data-gouv-bys:datagouv-apis` — low-level reference for Main / Metrics / Tabular / Dataservices APIs (vendored from the official MIT-licensed [datagouv/datagouv-skill](https://github.com/datagouv/datagouv-skill)). Use for non-targeting data.gouv work, or when another skill routes you here.

## Output layout

Each client produces this tree:

```
clients/<client>_<YYYY-MM-DD>/
├── client.yaml
├── discovery.md
├── cab-p.md
├── market-size.md
├── icp.yaml
├── recap.md
└── campaigns/
    ├── C01_<signal>_<persona>_<geo>/
    │   ├── ciblage.md
    │   ├── campaign.yaml
    │   └── leads.json
    └── ...
```

## Rules (non-negotiable)

- **ONE question at a time** in Discovery (never dump all 9 at once)
- **Always validate CAB-P with the client** before generating ciblages
- **Never invent dirigeants, CA, or effectif** — only use values returned by the API
- **Rate limit**: max 7 req/s on `recherche-entreprises.api.gouv.fr` per IP — batch and pause
- **NAF codes**: use the format `XX.XXZ` (e.g. `62.01Z`). Multiple values comma-separated.
- **Tranche d'effectif**: use INSEE codes (`NN`, `00`, `01`, `02`, `03`, `11`, `12`, `21`, `22`, `31`, `32`, `41`, `42`, `51`, `52`, `53`). See `references/tranches-effectif.md`.
- **Never overwrite `.env.local` without confirmation**
- **Never commit `clients/` data** — gitignored

## Stack assumed

- Claude Code CLI ≥ latest
- `curl` (for direct API calls when not going through MCP)
- Optional: BYS Outbound Engine repo cloned next to this one for handoff

## When in doubt

Read the relevant file in `references/`:
- `references/methodology-bys.md` — full CAB-P + ABM tiers + look-alike methodology
- `references/data-gouv-mcp.md` — exhaustive MCP tool reference
- `references/recherche-entreprises-api.md` — filters + examples for the public API
- `references/naf-codes.md` — NAF nomenclature, sectors A-U + sub-industries
- `references/tranches-effectif.md` — INSEE headcount codes
- `references/geo-filters.md` — départements, régions, EPCI codes
