# BYS Targeting Methodology (full reference)

> Sourced from the Build Your Sales playbook. Load this file when the `ciblage` skill needs the full method.

---

## Step 1 — Discovery (mandatory before any targeting)

**Objective** : Collect all necessary information about the client before building the strategy. No subsequent step starts without a complete discovery.

### 10 questions to ask (one at a time)

1. Company website URL
2. Company LinkedIn URL
3. Other useful URLs (Crunchbase, blog, case studies, landing pages)
4. Offer description in 2-3 sentences
5. Who are your current clients? (industries, sizes, geos)
6. What is your average deal size / ACV?
7. Do you have any client case studies / testimonials to use?
8. Who are your direct competitors?
9. Which countries to target? (mandatory — determines language, tone, legal rules)
10. Any exclusions? (existing clients, competitors, industries to avoid)

### Automatic enrichment

After client's answers, scrape:
- Website (Firecrawl) to fill missing info
- Company LinkedIn (RapidAPI) for headcount, recent posts, decision makers

### Output

`discovery.md` in the client folder with all 10 answers + enriched data + source URLs.

### Rules

- NEVER invent answers — if info is missing, ask
- NEVER proceed to CAB-P without complete discovery
- Question 9 (target country) is critical — it determines language, tone, legal rules

---

## Step 2 — CAB-P matrix

**Objective** : Transform discovery info into a structured matrix that connects offer to prospect pain. Foundation for the 10 ciblages.

### Definitions

- **Characteristics (Caractéristiques)** : what the product concretely does (features, specs)
- **Advantages (Avantages)** : why it's better than the alternative (differentiation)
- **Benefits (Bénéfices)** : business impact for the prospect (ROI, time saved, risk reduced)
- **Target Pains (Douleurs)** : specific pain points it solves (what keeps the prospect up at night)

### Reasoning flow

```
Offer → Benefits → Pains → Types of target companies
```

1. Start from the offer and its characteristics
2. Derive concrete business benefits
3. Identify pains these benefits solve
4. Determine which company types suffer from these pains

### Validation

Must be validated by the client before moving to ciblages. Ask:
- Are pains well formulated?
- Any missing benefits?
- Are characteristics up to date?

### Rules

- NEVER move to ciblages without CAB-P validation
- Pains must be formulated from the prospect's POV, not the seller's
- Prioritize business benefits (revenue, costs, time) over technical benefits

---

## Step 3 — 10 Ciblages (the heart of the method)

**Objective** : Build 10 ultra-targeted micro-campaigns of 30-50 leads each by combining CAB-P pains with relevance signals.

### Core principles

#### Relevance Data > Intent Data

Intent alone is noise in 90% of cases. We look for **relevance data** : contextual data that makes the message relevant. Micro-campaigns of 30-50 leads.

#### ABM Tiers

| Tier | Definition | Leads | Personalization |
|------|-----------|-------|----------------|
| 1 | Strong pain + strong relevance | < 50 | 1:1, strong hooks |
| 2 | Moderate pain + signals | 50-150 | Segmented, lite hooks |
| 3 | Profile match, weak signal | 150+ | Auto templates |

#### Sweet Spot

| Level | Precision | Verdict |
|-------|-----------|---------|
| 1 | Industry only | Too vague |
| 2 | + tenure | Insufficient |
| 3 | + tech stack / NAF + geo | **Sweet spot** |
| 4 | + traffic / growth / signal | **Ideal** |
| 5 | + recent hiring | Tier 1 only |

#### Look-alike

If the client has existing customers:
1. Extract SIREN/SIRET of top 5 customers
2. Get their median characteristics (NAF, tranche d'effectif, département, CA)
3. Build at least 1 ciblage on these median criteria

### Building the 10 ciblages

For each ciblage, apply:
- ABM Tier (T1 / T2 / T3) — diversify : ideally 2-3 T1, 4-5 T2, 2-3 T3
- Relevance data > intent data
- Contextual sweet spot (level 3-4)
- Look-alike if existing customers
- Cultural and linguistic rules for the target country

### Mandatory documentation per ciblage

Each ciblage documented in `ciblage.md` with:

```
- Date
- Tier (1 / 2 / 3)
- Persona (target titles)
- Seniority (ATL or BTL)
- Industry (NAF + libellé)
- Size (headcount tranche INSEE)
- Geo (région / départements)
- Language
- Signal (trigger event)
- Pain (from CAB-P)
- Angle (email approach)
- Hook type (Strong for T1, Lite for T2-T3)
- Estimated TAM (via API)
- API filters (NAF + tranche + géo + catégorie + etc.)
```

### Campaign naming convention

`C{01-10}_{signal}_{persona}_{geo}`

- signal: `funding`, `hiring`, `growth`, `newleader`, `techchange`, `lookalike`, `expansion`, `compliance`, `seasonal`, `pain-trigger`
- persona: `vp-sales`, `cto`, `head-marketing`, `ceo`, `daf`, `dpo`, `head-of-people`...
- geo: `fr`, `fr-idf`, `fr-aura`, `fr-paca`, `fr-occitanie`, `fr-grand-est`...

### Rules

- 30-50 leads per campaign max
- 1-2 contacts per company max
- Always target sweet spot level 3-4 minimum
- Diversify signals across the 10 campaigns
- NEVER create a campaign without an identified pain from the CAB-P

---

## Step 4 — Market Sizing (TAM/SAM/SOM)

See `references/recherche-entreprises-api.md` for the full API reference and `skills/market-size/SKILL.md` for the workflow.

### Funnel multipliers (BYS baseline)

| Step | Median rate |
|---|---|
| Email sent → opened | 50-70% |
| Opened → replied | 5-9% (with personalization) |
| Replied → meeting | 30-50% |
| Meeting → opportunity | 40-60% |
| Opportunity → closed-won | 15-30% |

### SOM scenarios

- Conservative: 1% of SAM reached / 12 months
- Realistic: 2% of SAM reached
- Optimistic: 3% of SAM reached (strong brand + top deliverability + fresh signals)

---

## Style rules for the whole methodology

- French language by default for the BYS audience
- Always cite the data source (data.gouv.fr / API Recherche d'entreprises, snapshot date)
- Never invent SIRENs, dirigeants, headcounts, or CA — only use API responses
- Rate-limit : 7 req/s on the public API, add `User-Agent: data-gouv-bys/0.1` header
