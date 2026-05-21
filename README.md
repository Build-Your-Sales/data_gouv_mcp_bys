# data-gouv-bys

> Build Your Sales | Version 0.1 | Mai 2026
>
> Un plugin Claude Code qui transforme la base **data.gouv.fr** en moteur de **ciblage B2B** : tu décris ton offre, Claude construit ta matrice CAB-P, calcule ton TAM/SAM/SOM, propose 10 micro-campagnes ultra-ciblées avec les vraies entreprises françaises, et passe la main à l'[Outbound Engine](https://github.com/Build-Your-Sales/copy_bys_claude_outbound_engine) pour l'enrichissement + l'envoi Lemlist.

---

## TL;DR

```bash
# 1. Installer Claude Code (si pas déjà fait)
curl -fsSL https://claude.ai/install.sh | sh

# 2. Cloner ce repo
git clone https://github.com/Build-Your-Sales/data_gouv_mcp_bys.git
cd data_gouv_mcp_bys

# 3. Brancher le MCP data.gouv (public, sans clé)
claude mcp add --transport http datagouv https://mcp.data.gouv.fr/mcp

# 4. Installer le plugin
claude plugin install ./

# 5. Lancer le toolkit
claude
> /data-gouv-bys:data-gouv-bys
```

Le routeur te guide ensuite vers `setup → ciblage → market-size → handoff-outbound`.

---

## Ce que le plugin fait

| # | Skill | Résultat |
|---|---|---|
| 1 | `data-gouv-bys` | Vue d'ensemble, routage selon ton besoin |
| 2 | `setup` | Vérifie le MCP + crée le dossier client |
| 3 | `ciblage` | Discovery → CAB-P → 10 ciblages (méthode BYS) |
| 4 | `market-size` | TAM/SAM/SOM via API Recherche d'entreprises |
| 5 | `handoff-outbound` | Exporte les briefs + leads vers le repo outbound engine |
| 6 | `datagouv-apis` | Référence bas-niveau Main / Metrics / Tabular / Dataservices APIs — *vendorée depuis le [skill officiel data.gouv](https://github.com/datagouv/datagouv-skill) (MIT)* |

---

## Sources de données

| Source | URL | Auth | Quotas |
|---|---|---|---|
| MCP officiel data.gouv | `https://mcp.data.gouv.fr/mcp` | Aucune | — |
| API Recherche d'entreprises | `https://recherche-entreprises.api.gouv.fr/search` | Aucune | 7 req/s/IP |
| API Sirene (INSEE, via dataservices) | Catalogue MCP | Token INSEE (optionnel) | — |

Le **MCP officiel** sert à la découverte du catalogue (datasets, resources, metrics, tabular rows). L'**API Recherche d'entreprises** est l'endpoint qu'on utilise concrètement pour le ciblage : recherche par NAF, département, tranche d'effectif salarié, catégorie d'entreprise (PME/ETI/GE), CA min/max, dirigeants.

---

## Pré-requis

- Un abonnement Claude (Pro ou Max)
- **Claude Code CLI** installé — [claude.ai/code](https://claude.ai/code)
- `curl` (pour les appels REST directs à l'API publique)
- (Optionnel) Le repo [bys_claude_outbound_engine](https://github.com/Build-Your-Sales/copy_bys_claude_outbound_engine) cloné à côté pour le handoff

---

## Installation

### Étape 1 — Installer Claude Code CLI

```bash
curl -fsSL https://claude.ai/install.sh | sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
claude
```

Sélectionne `Claude account with subscription` et connecte-toi.

### Étape 2 — Cloner ce repo

```bash
git clone https://github.com/Build-Your-Sales/data_gouv_mcp_bys.git
cd data_gouv_mcp_bys
```

### Étape 3 — Brancher le MCP data.gouv

```bash
claude mcp add --transport http datagouv https://mcp.data.gouv.fr/mcp
```

Aucune clé API n'est nécessaire — le MCP est public et read-only.

### Étape 4 — Installer le plugin

Deux options :

**Option A — Plugin global (recommandé)**

```bash
claude plugin install ./
```

Les 5 skills sont disponibles depuis n'importe quel dossier.

**Option B — Local à la session**

```bash
claude --plugin-dir .
```

Charge le plugin uniquement pour la session en cours.

---

## Utilisation

### Étape 5 — Lancer le routeur

```
/data-gouv-bys:data-gouv-bys
```

Claude te demande ce que tu veux faire (nouveau client, market sizing, ciblage, handoff) et te route vers la bonne skill.

### Étape 6 — Setup du client

```
/data-gouv-bys:setup
```

Vérifie que le MCP est connecté, teste l'API Recherche d'entreprises, te demande le nom du client / expéditeur / budget, et crée le dossier `clients/<client>_<YYYY-MM-DD>/`.

### Étape 7 — Construire le ciblage

```
/data-gouv-bys:ciblage
```

Claude te pose **les 10 questions Discovery** une à une, génère la **matrice CAB-P**, te la fait valider, puis propose **jusqu'à 10 ciblages** (signal × persona × géo) en s'appuyant sur les vraies entreprises FR récupérées via l'API. Chaque ciblage est sauvegardé dans `campaigns/C01_<signal>_<persona>_<geo>/`.

### Étape 8 — Calculer la taille de marché

```
/data-gouv-bys:market-size
```

Pour chaque ciblage (ou pour ton ICP global) : TAM (toutes les entreprises FR matchant les critères larges), SAM (filtrées sur ton sweet spot d'effectif/CA/zone), SOM (1-3% du SAM réaliste). Sortie : `market-size.md` avec chiffres sourcés + scénarios.

### Étape 9 — Handoff vers l'outbound engine

```
/data-gouv-bys:handoff-outbound
```

Claude package les briefs (`client.yaml`, `cab-p.md`, `recap.md`, 10 `ciblage.md`) au format attendu par le repo [bys_claude_outbound_engine](https://github.com/Build-Your-Sales/copy_bys_claude_outbound_engine), te montre le chemin exact à copier, et te donne la commande à lancer dans l'autre repo.

---

## Architecture

```
.claude-plugin/         Manifeste du plugin (plugin.json + marketplace.json)
skills/                 5 skills (SKILL.md) — invocables via /data-gouv-bys:*
  ├── data-gouv-bys/    Routeur d'entrée
  ├── setup/            Onboarding + check MCP
  ├── ciblage/          Discovery → CAB-P → 10 ciblages
  ├── market-size/      TAM/SAM/SOM
  └── handoff-outbound/ Bridge vers l'outbound engine
references/             Documentation détaillée (NAF, geo, méthodologie, API)
templates/              Templates YAML/MD (icp, campaign, market-size)
clients/                Données client (gitignored)
CLAUDE.md               Instructions projet pour Claude
README.md               Ce fichier
```

---

## Méthode BYS

Le plugin applique la méthodologie **Build Your Sales** :

- **CAB-P** (Caractéristiques / Avantages / Bénéfices / Douleurs) — transformer l'offre en douleurs prospects
- **ABM Tiers** — segmenter en T1 (< 50 leads, 1:1), T2 (50-150, segmenté), T3 (150+, templates)
- **Relevance > Intent** — privilégier les signaux contextuels (NAF + effectif + ancienneté + zone) à l'intent pur
- **Sweet spot précision niveau 3-4** — industrie + tenure + tech/effectif + croissance/zone
- **30-50 leads par campagne max** — micro-campagnes ultra-personnalisées
- **1-2 contacts par entreprise max** — pas de spray

Détails complets dans [references/methodology-bys.md](references/methodology-bys.md).

---

## Limites à connaître

- **France uniquement** : l'API Recherche d'entreprises ne couvre que la France. Pour le multi-pays, utiliser Lemlist People DB (couvert par l'outbound engine).
- **Pas de contacts nominatifs** : l'API renvoie les dirigeants (CEO/président) mais pas les emails. L'enrichissement email/LinkedIn se fait par l'outbound engine.
- **Rate limit 7 req/s** : pour des TAM > 50k entreprises, prévoir 2-3 min de pagination.
- **Données non-diffusibles exclues** : certaines entreprises (option d'opposition INSEE) ne sont pas dans l'API publique.

---

## FAQ

**Pourquoi ce plugin si l'outbound engine fait déjà du ciblage Lemlist ?**
Lemlist People DB est multi-pays mais cher et incomplet sur la France (manque les TPE/PME hors-tech). data.gouv couvre **toutes** les entreprises FR enregistrées au RCS — 30M+ unités légales — gratuitement. C'est l'outil idéal pour le marché français.

**Est-ce que je peux exporter en CSV ?**
Oui — le skill `handoff-outbound` produit un `leads.json` compatible avec l'outbound engine. La conversion CSV est faite par l'outbound engine.

**Y a-t-il un coût ?**
Non. Le MCP data.gouv et l'API Recherche d'entreprises sont gratuits. Seul l'enrichissement (LinkedIn / news) dans l'outbound engine consomme des crédits Anthropic + Scrapingdog + RapidAPI.

**Quelle différence avec l'API Sirene de l'INSEE ?**
L'API Sirene INSEE (`portail-api.insee.fr`) nécessite un token, a des quotas serrés et renvoie les données brutes. L'API Recherche d'entreprises est un sur-ensemble géré par data.gouv : pas d'auth, indexée pour la recherche, enrichie (RGE, Qualiopi, ESS, dirigeants RNE).

---

## Crédits

La skill `datagouv-apis` est **vendorée** depuis le repo officiel [datagouv/datagouv-skill](https://github.com/datagouv/datagouv-skill) — licence MIT, mainteneurs : équipe data.gouv.fr / DINUM. La copie est dans `skills/datagouv-apis/` avec sa LICENSE upstream. Mise à jour : 2026-05-21.

Pour mettre à jour cette skill quand l'upstream change :
```bash
curl -sL https://raw.githubusercontent.com/datagouv/datagouv-skill/main/SKILL.md \
  -o skills/datagouv-apis/SKILL.md
# puis ré-appliquer le commentaire d'attribution en haut
```

## Liens

- Repo : [github.com/Build-Your-Sales/data_gouv_mcp_bys](https://github.com/Build-Your-Sales/data_gouv_mcp_bys)
- Outbound engine : [github.com/Build-Your-Sales/copy_bys_claude_outbound_engine](https://github.com/Build-Your-Sales/copy_bys_claude_outbound_engine)
- MCP officiel data.gouv : [github.com/datagouv/datagouv-mcp](https://github.com/datagouv/datagouv-mcp)
- **Skill officielle data.gouv (vendorée ici)** : [github.com/datagouv/datagouv-skill](https://github.com/datagouv/datagouv-skill)
- API Recherche d'entreprises : [recherche-entreprises.api.gouv.fr/docs](https://recherche-entreprises.api.gouv.fr/docs/)

---

Built by [BuildYourSales.tech](https://buildyoursales.tech)
