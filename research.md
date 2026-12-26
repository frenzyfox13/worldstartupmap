# World Startup Map — Research & Inspiration Notes

*A hands-on walkthrough of three websites we want to learn from, looking at how they are built, how they feel to use, what information they share, and how they actually earn money over the long run.*

---

## Quick Side-by-Side Picture

| Site | What it really is | Main feeling | Scale observed | How it earns money |
| :--- | :--- | :--- | :--- | :--- |
| [CityHop](https://cityhop.vercel.app/) | A playful world map of browser-based 3D city rides & walks | Joyful, light, inviting — zero clutter | 165 worlds in 125 cities | None visible yet (passion/community showcase) |
| [StartupMap](https://startupmap.one/) | A curated European map of startups that are hiring right now | Warm, calm, trustworthy, founder-led | 4,400+ startups, 16,000+ live roles, 300+ cities, 34 countries | **€749/month flat per company** (10 limited Featured slots) + partner packages |
| [StartupBlink](https://www.startupblink.com/startups) | A giant global ecosystem directory, rankings table & research house | Serious, dense, corporate & government-oriented | 269,618 startups, 1,500+ ecosystems, 100+ government partners | Pro data access, CSV exports, custom research, paid city/country portals, banner ads |

---

## 1. CityHop — [cityhop.vercel.app](https://cityhop.vercel.app/)

### What it is
CityHop is **not** a startup directory — it is a charming world map gathering 165 playable 3D city experiences created by makers around the world (like *Mumbai Auto*, *Ride Chennai*, *Isometric Bengaluru*, *Bike Around NYC*, *Mini Tokyo 3D*). It is still a wonderful reference for **how a map can make someone smile the moment it opens**.

### Page Structure & UI
- **Full-screen blueprint world map:** Almost the entire screen is a deep blue dot-grid world map. You feel pulled in immediately.
- **Floating top bar:**
  - Brand pill on the left (`CityHop`)
  - Wide rounded search bar (*"Search worlds by city, country or maker"*)
  - Two inviting action buttons on the right: **Surprise me** (random pick) and **Drive the map** (bright yellow main button)
- **Simple color-coded category pills:** Just underneath the search bar, each with a colored dot and live count:
  - `Ride (22)`, `Drive (63)`, `Walk (43)`, `Fly (23)`, `Rail (5)`, `Look (15)`
- **Trust & freshness badge:** Bottom-left says *"165 worlds in 125 cities · All live, checked 31 min ago"* — such a human way to show the list is cared for!
- **Bottom card strip:** Four translucent glass preview cards sit along the bottom showing a screenshot thumbnail, title, color dot + city, and a small link to the maker's post on X.
- **Directory view ("See all"):** Clicking **See all** softly blurs the map behind a clean 3-column grid of those same cards, with a **Back to the map** button.
- **Zoom controls:** Simple `+`, `−`, and "Show the whole world" buttons floating on the right edge.

### Information shown on each card
- Title (e.g., *Mumbai Auto*)
- Live screenshot thumbnail
- Category dot & verb + City (e.g., *Drive in Mumbai*)
- External link to the experience
- Optional credit link to the maker's tweet/post on X (e.g., `@prabhat_pgp`, `@flash1405`, `@mrdoob`)

### What we can borrow
- **Instant warmth and delight:** People remember a map that feels alive and inviting instead of looking like a cold spreadsheet.
- **Live freshness promise:** Showing *"checked 31 min ago"* quietly builds deep trust.
- **"Surprise me" discovery button:** A fun way to help curious visitors wander and share links with friends.
- **Glass preview strip → clean grid toggle:** Keeps the map wide open while still making browsing effortless.

### Gaps to keep in mind
- No company profiles, no saved lists, no accounts, and no built-in way to earn money.
- Purely external links — once you click a card, you leave the site.

---

## 2. StartupMap — [startupmap.one](https://startupmap.one/)

### What it is
A beautifully crafted, founder-run interactive map of European startups that are actively hiring. It is the **single best blueprint** for how a small team (or solo builder) can turn a map into a genuinely profitable, loved business.

- Main Map: [startupmap.one](https://startupmap.one/)
- Featured / Pricing page: [startupmap.one/advertise](https://startupmap.one/advertise)
- Sample Startup Profile: [startupmap.one/startup/conveo_be](https://startupmap.one/startup/conveo_be)
- Founder booking link shown on site: [cal.com/denysjw/30min](https://cal.com/denysjw/30min)

### Page Structure & UI
- **Left icon rail (collapsible sidebar):** Clean, quiet navigation broken into natural human groups:
  - *Search everything* (`⌘K`)
  - **Discover:** `Map`, `Jobs`
  - **Your search:** `Invites`, `Matches`, `Saved`, `Following` (free account nudges!)
  - **Community & extras:** `Most Wanted`, `Guide`, `Newsletter`, `For startups`, `Get featured · 6 slots left`
  - `Log in or sign up`
- **Split-screen map + card list:**
  - Left side shows a scrollable list of startups matching the visible map area (updates dynamically as you pan!).
  - Top of the panel shows exact live numbers (e.g., *4,339 startups · 15,988 open roles*), search bar, `Filters` button, a green `Hiring now (1,308)` toggle pill, and `Sort: Signal / Most roles / A–Z`.
  - Bottom of the list panel has quiet helper links: `Submit a startup · Feedback · Privacy`.
  - Right side is a soft cream-and-sage Mapbox map with rounded logo pins and a floating founder avatar (`By Jan-Willem`) plus a megaphone button for `Get featured`.
- **Visual mood:** Warm ivory paper background, dark espresso ink text, subtle rounded borders, and a delicate gold/foil border on paid Featured cards. It feels like a thoughtful magazine rather than a noisy job board.

### Information shown on each startup card
- Company logo + green dot if actively hiring
- Name + Verified or Featured checkmark badge
- City, Country (e.g., *London, United Kingdom*)
- Open roles pill button (e.g., `35 open roles →`)
- Short 2-line human-readable description
- Pills at the bottom: `Featured` (if paid), top investors (`Y Combinator +4`), funding stage & amount (`Series A, €43.1M`), and year founded (`2024`)

### Traffic & Growth Engine (SEO Pages)
Even inside the footer, StartupMap builds hundreds of focused landing pages that bring steady search visitors every month:
- **Jobs by city** (136 pages — e.g., `/jobs/london`, `/jobs/munich`, `/jobs/paris`, `/jobs/berlin`)
- **Jobs by country** (58 pages — e.g., `/jobs/germany`, `/jobs/united-kingdom`)
- **Jobs by role** (10 pages — `/jobs/remote`, `/jobs/internship`, `/jobs/engineering`, `/jobs/sales`, `/jobs/design`, etc.)
- **Startups by city** (66 pages — e.g., `/map/london`, `/map/paris`, `/map/tallinn`, `/map/barcelona`)
- **Startups by sector** (8 pages — `/startups/europe/ai`, `/startups/europe/fintech`, `/startups/europe/healthtech`, `/startups/europe/climatetech`, `/startups/europe/biotech`, etc.)
- **Guides & Newsletter** (`/guide`, `/newsletter`, `/spotlight`, `/compare`)

They openly share their live reach on `/advertise`: **72,000 monthly visitors**, **232,000 monthly page views** (+20% month-over-month), **~3,400 Sunday newsletter readers**, **11,402 LinkedIn followers** (5.6M impressions since March), and **3,800+ candidate profiles** in their talent pool.

### How StartupMap Earns Money
This is brilliantly simple and human:
- **One clear plan — €749/month flat per company** (billed monthly via Stripe, no contract, cancel anytime, live within the hour).
- **Scarcity that protects quality:** Only **10 Featured slots** total across the map (at the time of our visit, 4 were filled — *Conveo*, *Harmoney*, *Duely*, *Kolum* — and 6 were open).
- **Zero-effort promise for buyers:** *"Your jobs sync every night from your ATS (Ashby, Greenhouse, Lever, Teamtailor, Personio, Workable, and more)."*
- **Four channels bundled into one price:**
  1. Pinned at the top of the map & jobs page with the gold/foil frame and checkmark.
  2. Pushed into matching candidate feeds and top of Following lists.
  3. Top slot in the weekly Sunday newsletter (*"2× clicks in the top slot"*).
  4. A dedicated LinkedIn post whenever the startup has news (funding, new office, big hire).
- **Smart trust & conversion touches:**
  - *"See what's already happening for your startup"* — founders can pick their company and see the free views & apply clicks they got in the last 30 days **before** paying a cent!
  - Real case study chart (Conveo jumped from ~8 clicks/week to ~31 clicks/week after being featured).
  - Monthly results report + `utm_source=startupmap` on every outbound link.
  - Price comparison slider showing how per-role sites (LinkedIn ~$4,200, startup.jobs $4,186, Wellfound $2,800) punish growing teams while a flat fee rewards them.
  - Founder note with photo (*"I review every startup on the map"* + 30-minute call link).
  - Custom **partner packages** for big brands or non-hiring products.

### Strengths & Opportunities to Beat It
- **Strength:** Unbeatable clarity, warm design, strong solo-founder trust, automatic data freshness, and a recurring subscription that companies gladly renew.
- **Opportunity for us:** StartupMap focuses **only on Europe** and **only on hiring**. A global map — or a focused region like India / Asia / emerging hubs — or adding investor/coworking/event layers, stays wide open.

---

## 3. StartupBlink — [startupblink.com/startups](https://www.startupblink.com/startups)

### What it is
A long-running (since 2017) global startup ecosystem research platform and ranking index. It serves **governments, economic development agencies, cities, universities, and corporate innovation teams** more than everyday founders or job seekers.

- Main Map & Rankings: [startupblink.com/startups](https://www.startupblink.com/startups)
- Pro Research & B2B page: [lp.startupblink.com/ecosystem-pro-research/](https://lp.startupblink.com/ecosystem-pro-research/)
- Example city/country portals: [singapore.startupblink.com](https://singapore.startupblink.com/), [seoul.startupblink.com](https://seoul.startupblink.com/), [somalia.startupblink.com](https://somalia.startupblink.com/), [uzbekistan.startupblink.com](https://uzbekistan.startupblink.com/)
- Ecosystem Report: [lp.startupblink.com/report/](https://lp.startupblink.com/report/)

### Page Structure & UI
- **Top announcement bar** promoting their latest report (e.g., *"Which ecosystem powers the global AI revolution?"*).
- **Header:** Logo, **Book a Demo** button (primary sales CTA), `Login`, hamburger menu.
- **Split-screen map with heavy filter bar:**
  - Left column: Sort by (`SB Score`), `Filters`, `Description keywords search` (Pro), `Search startups`, **Request Data (Pro)**, and **Add your startup**.
  - Top of map has horizontal category tabs: **Startups**, **Unicorns**, **Exits**, **Coworking spaces**, **Accelerators**, **Influencers**, **Organizations**, **Pantheon**.
- **Below the map (huge SEO & authority section):**
  - Long FAQ/editorial explanation of the map.
  - **Best Cities / Best Countries Ranking Table** (San Francisco #1, New York #2, London #3, etc.) showing Global Rank, Total Score & National Share, Annual Growth, and **locked columns** (`Quantity Score`, `Quality Score`, `Business Score`) with a blur/lock urging users to upgrade to Pro.
  - Table controls: `City View` / `Country View`, `Embed` widget button (smart backlink growth!), `Search`, `Industry / Subindustry / Region / Population` filters (all marked **Pro**), and `Download CSV file` (**Pro**).
- **Featured Startup Ecosystems carousel:** Cards showcasing government/city portals with Regional Ranking, Global Ranking, Population, and *"Go to portal →"*.
- **Data partner badges:** Crunchbase, Semrush, Statista.
- **Visual mood:** Older corporate blue portal feel; lots of banners, cookie consent overlay covering half the screen, and many lock icons.

### Information shown on each startup card
- Logo + Name (e.g., *DuckDuckGo*, *Zillow*, *BYJU'S*, *PolicyBazaar*)
- City, Country
- Industry | Sub-industry (e.g., *Fintech | Financial Services*)
- Proprietary **SB Score** (e.g., `SB Score: 863`)
- Only the **top 10 startups** are browsable for free; the remaining 269,608 require a Pro account.

### How StartupBlink Earns Money
High-ticket B2B & institutional sales rather than simple self-serve cards:
1. **Ecosystem Pro / Pro Research Access:** Paid accounts to browse 250,000+ profiles, run keyword searches, unlock sub-scores, and filter leaderboards.
2. **Customized Datasets:** Raw CSV/XLSX exports built to order by geography, industry, or funding stage.
3. **Bespoke Research & Consulting:** Custom benchmarking reports, market entry strategies, and strategic roadmaps.
4. **Government & City Portals ("Ecosystem Development"):** Cities and countries pay to get custom-branded portals (`city.startupblink.com`) and featured placement to attract founders and investment.
5. **Promotion & Advertising:** Banner ads (e.g., Taiwan report banner with *"Advertise with us"*) and sponsored ecosystem spotlights.

### Strengths & Opportunities to Beat It
- **Strength:** Massive authority, huge index of cities/countries, embeddable ranking tables that earn backlinks, and high-value government clients who pay big annual contracts.
- **Weakness / Opportunity:** The experience feels cluttered, dated, and frustrating for regular visitors because almost everything after the first 10 items is locked behind a "Book a Demo" wall. A faster, warmer, genuinely useful free map would immediately win over founders, investors, and job seekers.

---

## Key Lessons for Our Own World Startup Map

When we put all three side by side, the winning recipe becomes really clear:

1. **Feel like CityHop** — Fast, joyful, full-screen map that is genuinely fun to explore (color-coded dots, live freshness note, a playful discovery button, zero clutter on first visit).
2. **Earn like StartupMap** — Give 90% of the map away for free so people love it, bookmark it, and share it. Then charge **companies directly** (simple flat monthly subscription, limited featured slots, verified badge, newsletter & social spotlight) — and show them their free traffic stats *before* asking them to pay.
3. **Grow like StartupBlink (without the clutter)** — Build helpful city, country, and industry pages that show up in Google searches, add an **Embed** widget so local communities share our map, and eventually offer **Ecosystem Reports / City Portals / Custom Data** to universities, accelerators, and governments once our data grows strong.

---

## Ideas to Discuss & Decide Together

Before we design or write a single line of code, let's align on these big choices:

1. **Who is the map really for first?**
   - *Option A:* Job seekers & hiring startups (like StartupMap — fastest path to recurring revenue).
   - *Option B:* Global startup & ecosystem explorers (startups, unicorns, coworking, accelerators, investors — broader like StartupBlink).
   - *Option C:* A focused niche or region first (e.g., India, Southeast Asia, AI startups worldwide, remote-first startups) so we can have *deep, accurate* data instead of shallow global data on day one.
2. **How do we keep the data alive and trustworthy without burning out?**
   - Curated + community submissions + founder "Claim your profile"?
   - Automatic syncing (e.g., open jobs from ATS pages, public funding news, live website checks like CityHop)?
3. **Our first monetization path (long-term sustainable):**
   - Limited **Featured Startup** monthly slots (flat company fee, e.g., \$99–\$499/mo depending on market & traffic).
   - **Verified / Claimed Profiles** with custom links, open roles, and visitor analytics.
   - **Sponsored Ecosystem Spots** (accelerators, coworking spaces, VCs, dev tools, local city hubs).
   - **Newsletter + Social Spotlight** bundled with featured slots.
   - Later: **Paid Pro Data / CSV exports / City & Government Portals** once our database reaches serious scale.
4. **Look & feel direction:**
   - Warm editorial light map (StartupMap feel) vs. vibrant playful blue/dark map (CityHop feel)?

