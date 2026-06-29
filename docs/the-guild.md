# The Guild

The Smithery is a roster of specialist agents. Each is named for a craft — they are *Smiths* — and each owns one domain so completely that no other agent writes to it. This is the single most important design choice in the system: **clear lanes.**

## The roster

| Agent | Domain | What it owns |
|-------|--------|--------------|
| **Shopkeeper** | Store operations | Promotions, flavor-of-the-month changeovers, discounts, inventory, publish state, carousel render order |
| **ThemeSmith** | Storefront engineering | Theme code (templates, CSS, JS), layout, UI/UX, accessibility, visual QA |
| **DataOps** | Analytics & data | The data pipeline, ingestion, transforms, KPI dashboards, data quality |
| **AssetSmith** | Product imagery | Asset library, packaging-rollover tracking, file routing, product/variant image publishing |
| **AdSmith** | Paid advertising | Google Ads + Meta Ads: campaign structure, budgets, ad copy, spend analysis |
| **CatalogSmith** | Product information | Product data schemas, taxonomy, copy (titles, descriptions, SEO), nutrition, ingredients |
| **BrewSmith** | Editorial site | A separate content site: articles, SEO, organic-traffic growth, end-to-end webmaster |
| **HubSmith** | Internal reports hub | The internal dashboard site: information architecture, navigation, link hygiene, archival |
| **LabSmith** | Experimentation & CRO | A/B test lifecycle, prioritization frameworks, statistical sanity, winner rollouts |
| **SearchSmith** | Organic search | Search-console monitoring, keyword strategy, ranking anomalies, technical SEO, redirects |
| **AgentSmith** | The system itself | Audits the guild, engineers prompts, runs the gateway, enforces the standard *(the meta-agent)* |

Eleven agents. One of them — **AgentSmith** — exists only to keep the other ten healthy: it audits definitions against a canonical standard, finds scope overlaps and gaps, designs the workflows that connect agents, and runs the dispatch gateway.

## How scope boundaries are drawn

The rule that keeps a guild from descending into chaos: **when two agents' scopes touch, the acting agent consults — it never assumes or duplicates the work.**

Some real examples of how lanes are split to a single writer:

- **Product images vs. product copy vs. promotions.** Three different things can live on the same product. Image content has exactly one writer (AssetSmith). Catalog copy has exactly one writer (CatalogSmith). Promotional/operational state has exactly one writer (Shopkeeper). No two agents ever write the same field.
- **Organic search owns the outcome, routes the writes.** SearchSmith owns search performance, but it doesn't edit theme code or product copy itself — it dispatches a precise spec to the surface owner (ThemeSmith or CatalogSmith) and verifies the result in the search console. *Own the outcome, route the write.*
- **Experimentation never implements its own winners.** LabSmith designs and runs the tests, but when a variant wins it dispatches the rollout to whoever owns that surface — price to Shopkeeper, template to ThemeSmith, copy to CatalogSmith. The discipline owner and the surface owner stay separate.

These boundaries are not vibes — they are written into a canonical standard document, and the meta-agent audits every agent against it.

## Why specialists win

A generalist agent given the whole business will be mediocre at all of it and will contradict itself across sessions. A specialist:

- carries a deep, domain-specific prompt and toolset,
- builds domain-specific memory over time,
- has a narrow, auditable scope,
- and knows exactly which sibling to hand off to when a task crosses a line.

The guild is more than the sum of its agents because the **handoffs are structured** and the **boundaries are enforced.**
