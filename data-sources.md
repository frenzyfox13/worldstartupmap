# Public Startup Data Sources — Ready to Use

*No wasting weeks entering startups by hand. Here is the clean list of free, public, and trustworthy data sources from GitHub, government registries, public job boards, and TrustMRR so our World Startup Map can launch fast and stay fresh on its own.*

---

## Our #1 Star Source: TrustMRR (Verified Revenue)

- **Website:** [trustmrr.com](https://trustmrr.com/)
- **Marketplace:** [trustmrr.com/acquire](https://trustmrr.com/acquire)
- **Public REST API:** `GET /api/startups` and `GET /api/startups/{id}` (browse & filter by MRR, growth, category, price, sale status)
- **MCP Server:** `https://trustmrr.com/api/mcp` (and discovery profile at `https://trustmrr.com/api/mcp/discovery`)
- **What makes it special:**
  - Revenue comes **directly from Stripe and payment providers** — real verified numbers instead of guesses.
  - **13,154 startups joined in the last 12 months** (228 already sold).
  - Rich fields per startup: MRR, 30-day revenue, growth rate, category, tech stack, marketing channels, team size, funding status, asking price (if for sale).
- **Effort:** Low. Basic discovery is open; deeper filtering/details use a TrustMRR API key or OAuth.

> **Why this is huge for our map:**
> Neither StartupMap nor StartupBlink shows **verified revenue on a world map**. Putting real, Stripe-verified MRR badges alongside hiring startups gives founders, buyers, and curious visitors a reason to check our map every single week!

---

## Tier 1 — GitHub Open Datasets (Zero Effort, Ready JSON/CSV)

### 1. Y Combinator Companies API (`yc-oss/api`)
- **Repo:** [github.com/yc-oss/api](https://github.com/yc-oss/api)
- **All Companies JSON:** [yc-oss.github.io/api/companies/all.json](https://yc-oss.github.io/api/companies/all.json)
- **Metadata:** [yc-oss.github.io/api/meta.json](https://yc-oss.github.io/api/meta.json)
- **Daily Changes:** `https://yc-oss.github.io/api/changes/latest.json`
- **Freshness & Scale:** Updated **daily** by GitHub Actions (verified live today — Dec 26, 2026!). **6,425 companies**, 52 batches, 59 industries, 338 tags.
- **Fields included:** `name`, `website`, `small_logo_thumb_url`, `all_locations` (great for map pins!), `one_liner`, `long_description`, `team_size`, `industry`, `subindustry`, `tags`, `top_company`, `isHiring`, `batch`, `status`, `regions`, `stage`.
- **Cost & Auth:** **100% Free, no API key needed.**

### 2. Community Open Startup & Funding Repos on GitHub
Great places to pull extra CSV/JSON startup lists without building scrapers from scratch:
- **GitHub Topic `#crunchbase-alternative`:** [github.com/topics/crunchbase-alternative](https://github.com/topics/crunchbase-alternative) (includes open CC-licensed lists like `Tailr / funded-startups` across the US, Europe, India, and the Middle East)
- **GitHub Topic `#startup-funding`:** [github.com/topics/startup-funding](https://github.com/topics/startup-funding) (global funding rounds CSVs and notebooks)
- **GitHub Topic `#alternative-data`:** [github.com/topics/alternative-data](https://github.com/topics/alternative-data) (public registries & daily data dumps)
- **Open Sample Schemas:** `luminati-io/Crunchbase-dataset-samples` (helpful if we want to model our database fields cleanly)

---

## Tier 2 — Live Open Roles (Free, No Key Required)

This is the exact trick [StartupMap](https://startupmap.one/) uses to show **"Hiring now"** with zero manual work! Every major startup job board exposes a public, key-free JSON link:

| Platform | Public JSON Endpoint | What you get |
| :--- | :--- | :--- |
| **Greenhouse** | `https://boards-api.greenhouse.io/v1/boards/{slug}/jobs?content=true` | Live open roles + full descriptions |
| **Lever** | `https://api.lever.co/v0/postings/{slug}?mode=json` (`api.eu.lever.co` for EU) | Live open roles + plain text descriptions |
| **Ashby** | `https://api.ashbyhq.com/posting-api/job-board/{slug}?includeCompensation=true` | Live roles + salary & equity (when listed) |

- **Cost & Auth:** **100% Free, no API key needed.**
- **Effort:** Low. Store each startup's job board slug and refresh nightly (just like StartupMap does!).

---

## Tier 3 — Official Government Open Data Registries (Trustworthy & Legal)

When we want official verification, legal names, addresses, founding dates, or funding filings directly from the source:

| Region | Portal / API | What you get | Cost & Auth |
| :--- | :--- | :--- | :--- |
| **United States** | [SEC EDGAR API](https://www.sec.gov/edgar/sec-api-documentation) | Official company filings, financials, and Form D startup fundraising records | Free (just pass a `User-Agent` header) |
| **United Kingdom** | [UK Companies House API](https://developer.company-information.service.gov.uk/) | Active/dissolved status, registered address, directors, filing history | Free (free account API key) |
| **France** | [INSEE SIRENE API](https://api.insee.fr/) / [data.gouv.fr](https://www.data.gouv.fr/) | Official company directory, exact addresses, workforce bands, creation dates | Free |
| **India** | [data.gov.in](https://data.gov.in/) | Central & state open economic and registry datasets | Free (free account API key) |

---

## Tier 4 — Global Knowledge Graphs, Kaggle & Hugging Face

Helpful for filling out countries outside the US/Europe and grabbing extra tags, logos, or descriptions:

- **Wikidata (Global Knowledge Graph):** Query startups and companies worldwide with **country, founder, inception date, and status** via SPARQL — completely free, multilingual, and always open.
- **Hugging Face Datasets:** Ready-to-download startup lists like `jeffboudier/yc-companies-august-2025`, `chemouda/yc_startups`, and `datahiveai/ycombinator-companies`.
- **Kaggle:** Regional startup funding datasets (especially strong for **India, Europe, and global AI startups**).

---

## The Easiest, Smartest Starting Stack (Minimum Work!)

Instead of trying to merge 10 messy sources on day one, we can launch a genuinely exciting World Startup Map with just **three clean, automated feeds**:

1. **Startup list & map pins:** `yc-oss/api` (**6,425 companies** worldwide, updated daily, free JSON, already has cities + `isHiring` + logos + industries).
2. **Verified revenue layer:** **TrustMRR** (real Stripe-verified MRR, growth, and for-sale listings — our standout hook that sets us apart from StartupBlink and StartupMap!).
3. **Live "Hiring now" badge:** Public **Greenhouse / Lever / Ashby** JSON feeds refreshed once a night.

Then, once the map is live and people start visiting:
- Founders can **Claim their startup** or **Submit a startup** for free.
- We layer in regional **Government registries** (UK, France, US, India) and **community datasets** for even deeper local coverage.
- We monetize with **simple Featured slots** (flat monthly fee), **for-sale/revenue spotlights**, and later **Pro data exports / city portals**.

---

## Next Step to Discuss
Want to start by checking what a few real rows look like from **yc-oss/api** and **TrustMRR**, and deciding the exact visual direction (using our `ui-ux-pro-max` / `oil-ui` design skills)?

