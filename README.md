# data-gouv-bys

> **Outil de ciblage B2B France pour directeurs commerciaux** — branché sur les données officielles de l'État (data.gouv.fr).
> Tu décris ton offre. Il te dit combien de boîtes tu peux toucher, qui cibler, et te prépare tes campagnes outbound.
>
> **0€ d'abonnement.** Données publiques. Méthode BYS éprouvée.

---

## ⚡ 30 secondes pour comprendre

Tu es directeur commercial. Tu te poses ces questions :

- "Combien de boîtes en France matchent mon ICP ?" → **TAM/SAM/SOM en 2 min**
- "Quelles entreprises cibler en priorité ?" → **10 micro-campagnes ciblées générées**
- "Comment lancer des emails personnalisés sans rien payer pour les data ?" → **Handoff vers Lemlist**

Ce dépôt te donne un assistant Claude qui fait tout ça **gratuitement**, branché sur **les 30 millions d'entreprises françaises enregistrées à l'INSEE**.

---

## 🎯 Pour qui c'est fait

✅ **Pour toi si** : tu es DirCo / CEO / Head of Sales d'une boîte B2B qui cible des entreprises **françaises**, et tu veux arrêter de payer 800€/mois à Apollo ou Cognism juste pour les data France.

❌ **Pas pour toi si** : tu cibles uniquement à l'international (US/UK/DACH...). Dans ce cas, va directement sur l'[Outbound Engine](https://github.com/Build-Your-Sales/copy_bys_claude_outbound_engine) qui utilise la base Lemlist multi-pays.

---

## 💡 3 cas concrets

### Cas 1 — Tu veux chiffrer ton marché

> *"Combien d'éditeurs de logiciels en Île-de-France avec 50-200 salariés ?"*

→ 30 secondes, tu as ton TAM, ton SAM, ton SOM, et le funnel attendu (combien de RDV, combien de deals).

### Cas 2 — Tu veux construire ta stratégie outbound

> *"Construis-moi une stratégie outbound complète pour mon offre de SaaS RH."*

→ L'assistant te pose 10 questions, génère ta matrice CAB-P, et propose 10 micro-campagnes ultra-ciblées (signal × persona × géographie) basées sur de **vraies entreprises françaises**.

### Cas 3 — Tu veux lancer tes campagnes

> *"OK les campagnes sont validées, passe à l'envoi."*

→ Bascule automatique vers l'[Outbound Engine](https://github.com/Build-Your-Sales/copy_bys_claude_outbound_engine) BYS qui enrichit tes leads (LinkedIn + news Google) et les injecte dans Lemlist, prêts à envoyer.

---

## 📋 Ce qu'il te faut avant de commencer

| # | Tu as besoin de | Comment l'obtenir | Coût |
|---|---|---|---|
| 1 | Un **Mac** ou un **PC Windows** | Tu en as déjà un, ne t'inquiète pas | — |
| 2 | Un abonnement **Claude Pro** ou **Max** | [claude.ai/upgrade](https://claude.ai/upgrade) | 18-100$/mois |
| 3 | Un compte **GitHub** | [github.com/signup](https://github.com/signup) | 0€ |
| 4 | **30 min** la 1ère fois (15 min après) | — | — |

**Pas de carte bancaire requise pour data.gouv.fr.** Tout est gratuit côté données.

---

## 🚀 Installation en 5 étapes (15 min)

> 💡 **Bloqué à une étape ?** Saute à la section [🆘 J'ai un problème](#-jai-un-problème--aide-moi) en bas du README.

### Étape 1 — Installer Claude Code (le terminal magique)

Claude Code, c'est l'application Claude qui tourne dans ton terminal. C'est elle qui va tout faire à ta place.

1. **Ouvre ton Terminal** :
   - Sur **Mac** : appuie sur `Cmd + Espace`, tape `Terminal`, appuie sur `Entrée`
   - Sur **Windows** : ouvre **PowerShell** (tape "powershell" dans le menu Démarrer)

2. **Colle cette commande** (clic droit > Coller, puis appuie sur Entrée) :

   ```bash
   curl -fsSL https://claude.ai/install.sh | sh
   ```

3. **Configure pour que ça marche partout** :

   ```bash
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
   ```

4. **Lance Claude** :

   ```bash
   claude
   ```

   Une page web s'ouvre → choisis **"Claude account with subscription"** → connecte-toi avec tes identifiants Claude Pro/Max → reviens dans le terminal.

> ✅ **Tu sais que c'est OK quand** : tu vois un prompt avec `>` qui clignote.

---

### Étape 2 — Télécharger ce dépôt

Toujours dans ton terminal :

```bash
cd ~/Desktop
git clone https://github.com/Build-Your-Sales/data_gouv_mcp_bys.git
cd data_gouv_mcp_bys
```

> ✅ **Tu sais que c'est OK quand** : tu tapes `ls` et tu vois `README.md`, `skills`, `references`, etc.

---

### Étape 3 — Brancher data.gouv (les données officielles)

```bash
claude mcp add --transport http datagouv https://mcp.data.gouv.fr/mcp
```

C'est tout. **Aucune clé API**, **aucun paiement**. Le serveur est public et gratuit.

> ✅ **Tu sais que c'est OK quand** : le message dit `Added MCP server "datagouv"`.

---

### Étape 4 — Installer le plugin BYS

```bash
claude plugin install ./
```

Si Claude te demande "Trust this plugin?" → réponds **Yes**.

> ✅ **Tu sais que c'est OK quand** : tu vois `Plugin installed: data-gouv-bys`.

---

### Étape 5 — Lancer l'assistant

```bash
claude
```

Une fois dans Claude, tape :

```
/data-gouv-bys:data-gouv-bys
```

L'assistant te demande ce que tu veux faire. Tu réponds en français. Il t'accompagne.

> 🎉 **C'est gagné.** Saute à [Utilisation](#-utilisation--les-4-commandes-à-connaître) pour la suite.

---

## 🎬 Utilisation — les 4 commandes à connaître

Une fois dans Claude (`claude` dans ton terminal), tape **une** des commandes ci-dessous selon ce que tu veux faire :

| Tu veux... | Tape ça |
|---|---|
| Démarrer un nouveau projet client | `/data-gouv-bys:setup` |
| Construire ta stratégie outbound complète (CAB-P + 10 ciblages) | `/data-gouv-bys:ciblage` |
| Juste chiffrer un marché (TAM/SAM/SOM) | `/data-gouv-bys:market-size` |
| Passer la main à l'outbound engine pour l'envoi | `/data-gouv-bys:handoff-outbound` |

> 💡 **Si tu ne sais pas par où commencer** : tape simplement `/data-gouv-bys:data-gouv-bys`. L'assistant te route vers la bonne commande.

### Exemple de conversation type

```
Toi   > /data-gouv-bys:market-size
Claude> Salut ! On va chiffrer ton marché. Tu vises quel secteur ?
Toi   > Les éditeurs de logiciels SaaS B2B
Claude> Parfait. Tu cibles toute la France ou une région ?
Toi   > Île-de-France principalement
Claude> OK. Quelle taille d'entreprise ? (effectif)
Toi   > 50 à 250 salariés
Claude> Je calcule via l'API data.gouv... 

        🎯 TAM (marché total potentiel) : 12 450 entreprises
        🎯 SAM (vrai cœur de cible) : 567 entreprises  
        🎯 SOM 12 mois (scénario réaliste 2%) : 11 entreprises
        
        Funnel attendu : ~3 réponses, ~1.4 RDV, ~0.15 deal/an
        
        Le SAM est solide. Tu veux que je génère les 10 ciblages ?
Toi   > Oui
```

---

## 💰 Combien ça coûte ?

| Poste | Coût |
|---|---|
| Données data.gouv (API publique) | **0€** |
| Plugin BYS | **0€** (open-source) |
| Abonnement Claude Pro | 18$/mois (déjà à toi) |
| Crédits Claude API (uniquement si tu utilises l'outbound engine pour les emails) | ~20$ pour 400 leads |

**TL;DR** : si tu restes côté ciblage + market sizing, **c'est 100% gratuit**. L'enrichissement LinkedIn + envoi Lemlist coûte ~0,05$/lead via l'outbound engine.

---

## ⏱️ Combien de temps ça prend ?

| Étape | Première fois | Les fois d'après |
|---|---|---|
| Installation | 15 min | — |
| `/setup` (dossier client) | 5 min | 2 min |
| `/ciblage` (10 ciblages complets) | 30 min | 15 min |
| `/market-size` (TAM/SAM/SOM) | 2 min | 1 min |
| `/handoff-outbound` | 5 min | 3 min |

**Total pour un brief complet + 10 campagnes prêtes à envoyer : 1h.** Avant, ça te prenait une journée entière.

---

## 🆘 J'ai un problème — aide-moi

### ❌ "command not found: claude" après l'installation

**Cause** : le PATH n'est pas configuré.
**Solution** :
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```
Si tu utilises bash : remplace `~/.zshrc` par `~/.bashrc`.

### ❌ "git: command not found"

**Cause** : Git n'est pas installé.
**Solution** :
- **Mac** : tape `xcode-select --install` et appuie sur Entrée. Une fenêtre s'ouvre → clique "Installer".
- **Windows** : télécharge depuis [git-scm.com](https://git-scm.com/download/win) et installe avec les options par défaut.

### ❌ Claude ne reconnaît pas mes commandes `/data-gouv-bys:*`

**Cause** : le plugin n'est pas installé OU il faut relancer Claude.
**Solution** :
1. Quitte Claude (`Ctrl+C` deux fois)
2. Va dans le dossier du repo : `cd ~/Desktop/data_gouv_mcp_bys`
3. Réinstalle : `claude plugin install ./`
4. Relance : `claude`

### ❌ "permission denied" sur les commandes

**Cause** : tu n'as pas les droits sur le dossier.
**Solution** : ajoute `sudo` devant la commande (ex : `sudo claude plugin install ./`). Le terminal te demandera ton mot de passe Mac/Windows — c'est normal.

### ❌ L'API data.gouv ne répond pas (erreur 429)

**Cause** : tu as fait trop de requêtes trop vite (max 7/seconde).
**Solution** : attends 30 secondes et relance. L'assistant gère ça tout seul, mais si tu fais des choses en parallèle ça peut arriver.

### ❌ "Le TAM affiche exactement 10 000"

**Cause** : l'API plafonne à 10 000 résultats. Ton marché est probablement plus gros que ça.
**Solution** : dis à Claude "décompose par région" — il fera 13 requêtes (une par région française) et additionnera.

### ❌ Je suis complètement perdu

**Pas de panique.** Trois options :

1. **Demande directement à Claude** : tape `aide` ou `je suis bloqué à l'étape 3` — il comprend le français et te débloque.
2. **Regarde la vidéo de démo** : *(lien à ajouter par Enzo)*
3. **Contacte-nous** : [enzo.luciano@buildyoursales.tech](mailto:enzo.luciano@buildyoursales.tech) — on te répond sous 24h.

---

## 🧭 Méthode BYS — comment l'assistant pense

L'assistant applique la méthodologie **Build Your Sales** :

- **CAB-P** : il transforme ton offre en douleurs prospects (Caractéristiques → Avantages → Bénéfices → Douleurs)
- **ABM Tiers** : il segmente en T1 (<50 leads, 1:1), T2 (50-150, segmenté), T3 (150+, templates)
- **Relevance > Intent** : il privilégie les signaux contextuels (NAF + effectif + ancienneté + zone) au pur "intent"
- **Sweet spot précision niveau 3-4** : industrie + tenure + tech/effectif + croissance/zone
- **30-50 leads par campagne max** : micro-campagnes ultra-personnalisées
- **1-2 contacts par entreprise max** : pas de spray-and-pray

> 📖 La méthode complète est dans [references/methodology-bys.md](references/methodology-bys.md) si tu veux creuser.

---

## ❓ FAQ

**Pourquoi gratuit alors qu'Apollo/Cognism coûtent 800€/mois ?**
Apollo et Cognism vendent l'accès à leurs bases scrapées. Data.gouv expose **les données officielles** des 30M+ d'entreprises FR (source INSEE) en open data. C'est la même qualité, parfois meilleure pour la France, et c'est public.

**Quelle différence avec ma base Lemlist ?**
Lemlist People DB est multi-pays mais incomplète sur la France (manque les TPE/PME hors-tech). Data.gouv couvre TOUT le tissu économique français (artisans, BTP, restau, industrie, agences, etc.). C'est complémentaire.

**Est-ce que je peux exporter en CSV pour Salesforce / HubSpot ?**
Oui. Demande à Claude : *"Exporte mes leads en CSV pour Salesforce"*. Il te génère le fichier avec les colonnes que tu veux.

**Les données sont-elles à jour ?**
Oui, l'API se met à jour quotidiennement depuis le RNCS / INSEE. Les dirigeants sont issus du RNE (Registre National des Entreprises).

**Est-ce que j'ai les emails ?**
**Non**, l'API ne contient PAS les emails (c'est légalement interdit en RGPD). Tu auras : nom de la boîte, SIREN, adresse, NAF, effectif, CA, dirigeant principal. L'enrichissement email se fait via l'[Outbound Engine](https://github.com/Build-Your-Sales/copy_bys_claude_outbound_engine) qui utilise Lemlist (legal, conforme RGPD).

**Je ne suis vraiment pas technique. Est-ce que ça va marcher pour moi ?**
Oui. Si tu sais installer une app sur ton ordinateur et copier-coller du texte, tu sais utiliser ça. La 1ère fois est un peu déroutante, après c'est juste de la conversation avec Claude en français.

---

## 🔗 Liens utiles

- 🏠 **Site BYS** : [buildyoursales.tech](https://buildyoursales.tech)
- 📧 **Contact** : [enzo.luciano@buildyoursales.tech](mailto:enzo.luciano@buildyoursales.tech)
- 🚀 **Outbound Engine** (étape suivante) : [github.com/Build-Your-Sales/copy_bys_claude_outbound_engine](https://github.com/Build-Your-Sales/copy_bys_claude_outbound_engine)
- 📊 **API officielle Recherche d'entreprises** : [recherche-entreprises.api.gouv.fr/docs](https://recherche-entreprises.api.gouv.fr/docs/)
- 🤖 **MCP officiel data.gouv** : [github.com/datagouv/datagouv-mcp](https://github.com/datagouv/datagouv-mcp)

---

## 🙏 Crédits

- Méthodologie **CAB-P + 10 ciblages** : [Build Your Sales](https://buildyoursales.tech)
- Skill **datagouv-apis** (`skills/datagouv-apis/`) : vendorée depuis le repo officiel MIT [datagouv/datagouv-skill](https://github.com/datagouv/datagouv-skill) — équipe data.gouv.fr / DINUM
- Plugin développé par [Enzo Luciano-Marty](https://github.com/enzo-bys) — Build Your Sales

Pour resynchroniser la skill upstream :
```bash
curl -sL https://raw.githubusercontent.com/datagouv/datagouv-skill/main/SKILL.md \
  -o skills/datagouv-apis/SKILL.md
# puis ré-appliquer le commentaire d'attribution en haut du fichier
```

---

## 🛠️ Pour les devs (architecture)

<details>
<summary>Clique pour déplier</summary>

### Structure

```
.claude-plugin/         Manifest plugin (plugin.json + marketplace.json)
skills/                 6 skills (SKILL.md)
  ├── data-gouv-bys/    Routeur d'entrée
  ├── setup/            Onboarding + check MCP
  ├── ciblage/          Discovery → CAB-P → 10 ciblages
  ├── market-size/      TAM/SAM/SOM
  ├── handoff-outbound/ Bridge vers l'outbound engine
  └── datagouv-apis/    Référence Main/Metrics/Tabular (vendoré MIT)
references/             Documentation détaillée (NAF, geo, méthodologie, API)
templates/              Templates YAML/MD (icp, campaign, market-size)
clients/                Données client (gitignored)
CLAUDE.md               Instructions projet pour Claude
README.md               Ce fichier
```

### Sources de données

| Source | URL | Auth | Quotas |
|---|---|---|---|
| MCP officiel data.gouv | `https://mcp.data.gouv.fr/mcp` | Aucune | — |
| API Recherche d'entreprises | `https://recherche-entreprises.api.gouv.fr/search` | Aucune | 7 req/s/IP |

Le MCP sert à la découverte du catalogue (datasets, resources, dataservices, metrics). L'API Recherche d'entreprises est l'endpoint qu'on utilise pour le ciblage concret.

### Limites techniques

- **France uniquement** (l'API ne couvre que la France)
- **Pas d'emails** dans les résultats (RGPD)
- **Plafond `total_results` = 10 000** → décomposer par département pour les gros marchés
- **Rate limit 7 req/s** sur l'API Recherche d'entreprises
- **Données non-diffusibles exclues** (opposition INSEE)

### Tests

```bash
# Smoke test API
curl -s "https://recherche-entreprises.api.gouv.fr/search?q=la+poste&per_page=1" \
  -H "User-Agent: data-gouv-bys/0.1" | jq '.total_results'

# Valider les manifests
python3 -c "import json; json.load(open('.claude-plugin/plugin.json'))"
python3 -c "import json; json.load(open('.claude-plugin/marketplace.json'))"
```

</details>

---

Built with ❤️ by [Build Your Sales](https://buildyoursales.tech).
