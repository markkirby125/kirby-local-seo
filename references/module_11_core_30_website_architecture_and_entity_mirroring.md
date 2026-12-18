# Module 11: The Core 30 Website Architecture & Entity Sitemap Blueprint

*Source: Caleb Ulku ("How to Rank #1 on Google Maps (Core 30 Method)", "OWN Your City in a MONTH with This SEO Guide") & Edward Sturm ("The 30-Page Local SEO Hack Google's AI Is Already Rewarding"). October 2026.*

The traditional agency practice of publishing weekly informational blog posts (*"5 Signs Your Boiler Needs Repair"*, *"Why Backup Matters for Small Business"*) is, per the sources above, a poor first investment for a local SMB whose commercial service pages are not yet built: generic informational posts tend to win little local-intent traffic and pass little geographic relevance to the Google Business Profile. Build the commercial pages first (Module 4 §4.2); useful, practitioner-led blog posts can follow ([`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §21.2).

This module is the **single canonical home** for Caleb Ulku’s **Core 30 Architecture**: a surgical 30-to-38-page commercial sitemap that mirrors every GBP category, sub-service, and regional hub 1:1.

---

### **11.1 Architecture Selection Matrix: Five-Page Lean vs. Core 30**

To prevent architectural conflict across local builds, select the site topology based on business maturity and service breadth:

| Deployment Stage | Target Architecture | Canonical Specification | When to Deploy |
|---|---|---|---|
| **Stage 1: Greenfield / Micro-Budget Launch** | **5-Page Lean Site** | Module 4 §4.2 & [`kirby-scrappy-local-launch`](../../kirby-scrappy-local-launch/SKILL.md) | Brand-new domain, single primary trade, <$100 launch budget, rapid 7-day validation. |
| **Stage 1.5: Single-GBP Proven Local Operator** | **21-Page Blueprint + 6-Page Trust Arch** | **Module 11 §11.5–§11.6** | Single GBP local trades/services operator scaling proven towns + job proof without doorway bloat (`seo.local.location_pages_and_shingling`, `seo.local.service_pages_and_trust`). |
| **Stage 2: Established Multi-Service / City Domination** | **Core 30 Sitemap** | **Module 11 §11.2–§11.4** | Established operator, multiple secondary GBP categories, competitive metropolitan/suburban market, scaling into AI Overviews and Ask Maps. |

---

### **11.2 The Core 30 Sitemap Topology**

Google’s local ranking algorithms and LLM crawlers parse websites as hierarchical entity trees. When a website bundles 15 services onto a single generic `/services` page, Google assigns fractional semantic confidence to each capability. Dedicating one structured commercial page to every discrete entity maximizes machine trust.

```
                          ┌────────────────────────────┐
                          │   Homepage (Primary Hub)   │
                          │  Primary GBP Category +    │
                          │      Headquarters City     │
                          └─────────────┬──────────────┘
                                        │
         ┌──────────────────────────────┼──────────────────────────────┐
         ▼                              ▼                              ▼
┌────────────────────┐        ┌────────────────────┐        ┌────────────────────┐
│  Tier 1: Category  │        │ Tier 2: Atomic     │        │ Tier 3: Regional   │
│  Pillar Pages      │        │ Sub-Service Pages  │        │ Geo-Hub Pages      │
│  (GBP Secondaries) │        │ (GBP Service Menu) │        │ (Gate 0 Compliant) │
├────────────────────┤        ├────────────────────┤        ├────────────────────┤
│ 4–8 Pages matching │        │ 10–15 Pages for    │        │ 5–8 Adjacent Town  │
│ exact secondary    │        │ high-margin tasks  │        │ Hubs passing the   │
│ GBP categories     │        │ & industry niches  │        │ Module 7 Swap Test │
└────────────────────┘        └────────────────────┘        └────────────────────┘
```

1. **The Root Hub (1 Page — Homepage)**:
   - Targets the **Primary GBP Category + Primary Headquarters City** (e.g., `Managed IT Support Ascot`).
   - Embeds the live Google Review widget, primary NAP matching GBP digit-for-digit, and links directly to all Tier 1 category pillars.
2. **Tier 1: Secondary Category Pillar Pages (4–8 Pages)**:
   - One dedicated pillar page for every secondary category selected inside the GBP dashboard (e.g., `Computer Security Service`, `Data Recovery Service`, `Computer Consultant`, `Telecommunications Service`).
   - *Rule*: Never add a secondary category to GBP unless its corresponding Tier 1 pillar page is live on the website (Module 8 §8.2).
3. **Tier 2: Atomic Sub-Service & Vertical Pages (12–16 Pages)**:
   - One dedicated page for each core commercial service listed under the GBP Services menu (e.g., `Microsoft 365 Cloud Migration`, `Business VoIP Phone Systems`, `Ransomware Recovery & Firewall Setup`) plus high-margin B2B industry verticals (e.g., `IT Support for Law Firms`, `IT Support for Dental Practices`).
4. **Tier 3: Differentiated Regional Geo-Hubs (5–8 Pages)**:
   - Targets high-value neighboring towns within the 15–25 mile service radius.
   - **Mandatory Compliance Gate**: Every Geo-Hub page MUST pass **Gate 0 and the 10-Rule Differentiation Swap Test** defined in Module 7 §7.3–§7.5 (localized job proof, hyper-local commercial landmarks, zero template spinning).
5. **Tier 4: Commercial Trust & Pricing Anchors (4–6 Pages)**:
   - Dedicated pages for `/pricing` (transparent base pricing and cost drivers), `/case-studies`, `/about` (real leadership/team E-E-A-T), and `/contact` (embedded map CID and SLA commitments).

---

### **11.3 On-Page Structural Blueprint for Every Core 30 Page**

Every service page inside the Core 30 architecture must adhere to a strict 6-block structural template designed for simultaneous human conversion and LLM table extraction:

1. **Title Tag & H1 Parity**:
   - `<title>`: `[Exact GBP Category/Service Name] in [Target City] | [Brand Name]`
   - `<h1>`: Direct commercial match addressing the immediate customer problem.
2. **Above-the-Fold Trust & NAP**:
   - Exact header phone parity, live review rating badge, and clear SLA response commitment.
3. **Problem-to-Deliverable Scope Table**:
   - Use clean HTML `<table>` markup detailing what is included, turnaround times, and technical standards. LLMs disproportionately extract structured HTML tables over dense prose paragraphs.
4. **Transparent Base Pricing & Cost Drivers**:
   - Publish explicit starting rates, per-unit/per-seat tiers, and cost variables (cross-reference [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §17 and Module 8 §8.1).
5. **Linear 4-Step Customer Journey**:
   - Detail the exact 4-step operational sequence from initial call to job completion.
6. **Pre-Seeded Conversational FAQ (Two-Tier, Zero-Invention — `kb_get("seo.ai_search.about_and_faq_architecture")`)**:
   - Answer **4–8** hyper-specific local pricing, emergency SLA, insurance coverage, and technical compatibility questions mined from real calls/chat/emails or a 20-minute owner debrief (never generic *"Write 50 FAQs"* prompts) using **plain crawlable HTML** (avoid hiding core answers in JS-only accordions) and **single-sentence brand-named BLUF** answers (no orphan `"we"`/`"it"`). Pair these page-specific FAQs with one master Brand `/faq` page (*who you serve and do not serve*). *(Schema note: Google retired `FAQPage` rich results **May 7, 2026**, GSC report/Rich Results Test **June 2026**, and GSC API support **August 2026** — treat `FAQPage` JSON-LD strictly as optional structured clarity, never for SERP accordions.)*

---

### **11.4 Internal Linking Circuit & Navbar Discipline**

* **The Topical Silo Circuit**: Link Homepage ➔ Tier 1 Category Pillar ➔ Tier 2 Atomic Sub-Services, with bidirectional links back to the parent pillar and lateral links to 2–3 related sub-services.
* **Ban on 100-Link Megamenu Bloat**: Keep global navigation lean (maximum 10–15 top-level links). Dividing internal PageRank across 100+ footer/header links starves primary revenue pages of ranking equity (Module 8 §8.3).
* **Service Page Conversion Parity (Module 7 §7.11 & [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §21.1; *(layout, CTA and pricing bullets: directional, single-source heuristic; Credentials & Proof and the PII/coverage rules below are mandatory house rules per §7.11)*):**
  * *Scope & Subpage Split:* Pair every Core 30 Problem-to-Deliverable Scope Table with an explicit **What's Included / What Isn't** exclusion boundary and, only where intents genuinely differ with unique scope content, **Intent-Split subpages** (`repairs` / `servicing` / `new installs`; or link existing Tier 2 pages), banning `3,000`-word informational blog walls on commercial service URLs.
  * *First-Screen Conversion Chrome:* Pair dual **Call + Book Online** first-screen buttons (for Stage 2 Core 30 pages, except [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §6.3 premium/high-status CTA withholding; single primary CTA remains valid for Module 4 §4.2 Day-1 5-page Service Page 1 unless Stage 2 conversion parity is applied) with **"From"** price + next live booking slot (never fabricated; omit if no live source) and the Linear 4-Step Customer Journey above (§21.1 item 4's 3-step scope block is an optional compact variant that does not replace the 4-step journey).
  * *Credentials & Proof:* Display real regulator-published trade accreditation numbers (`Gas Safe`, `SRA`, `GDC` where applicable + verified technician names/photos with consent per Module 6 §6.7).
  * *Local Coverage Widget & Tier Scoping:* Pair an interactive **zip/postcode lookup (matching Gate 0-served areas with no unneeded PII retention) + local map** (banning 50-town footers while preserving Rule 7 neighbor links), scoping service+town `<h1>` — distinct from `<title>` — and postcode lookup to pages that target a named town (Tier 3 geo-hubs and town-specific local geo service pages per Module 3 §3.6); Tier 1/Tier 2 pages follow §11.3 item 1 as written.

---

### **11.5 The 21-Page Local Blueprint & Two-Gate `/areas/` Hub (Kasra Dash, Dec 2026)**

*Canonical `agent-kb` node: `kb_get("seo.local.location_pages_and_shingling")`.*

For single-GBP local operators, build a lean **21-Page Blueprint** before scaling to Core 30 so every URL carries real job proof and zero doorway bloat:

| Group | Count | Mandatory Specification |
| :--- | :--- | :--- |
| **Homepage** | `1` | Owns the **base town** for a single GBP (**ban duplicate base-town slug**); dual CTAs + price + availability above the fold; flat slugs permitted sitewide. |
| **Core Service Pages** | `4` | **400–500w** scannable copy (no 3,000w bloat), **plain-text** accreditation/registration numbers, direct link to `/how-our-prices-work` beside the Call CTA. |
| **Trust Pages** | `3–6` | Core About/Team, Reviews, Contact (real address + **real local phone**, never a call-tracking line replacing NAP; zero `AggregateRating`/`Offer` JSON-LD) — expanded to the **6-Page Trust Architecture** (§11.6). |
| **Proven Location Pages** | `6–7` | Closest proven towns with real job photos + suburb-matching reviews (passing `>=60%` unique & `<25%` 8-word shingle overlap; town-swap = doorway; 2mo 0 visits = collapse). |
| **`/areas/` Staging Hub** | `1` | Lists `10–15` secondary towns (`20–40mi` radius) with service map + concise summaries — zero crawl bloat. **Two-Gate Promotion Rule:** keep a town parked on `/areas/` until **BOTH** (a) completed jobs/photos exist in that town **AND** (b) GSC shows query demand; scale new location pages only with real job velocity under a single-variable change log. |
| **Completed Job Pages** | `5+` | Unique `<h1>`, job brief, materials used, authentic photos with `ImageObject` JSON-LD, real price bracket, matching customer review, and exact-match anchors to parent service + location pages. |

---

### **11.6 The 6-Page Trust Architecture, Claims-vs-Proof & Dec 2026 Registry Verification**

*Canonical `agent-kb` nodes: `kb_get("seo.local.service_pages_and_trust")`, `kb_get("seo.core_updates.dec2026_entity_and_topical_map")`.*

1. **The 6-Page Trust Architecture (Mandatory for Local Service Entities):**
   - `/how-our-prices-work` — Exact call-out fee, first-hour increment, fixed-price scope boundaries, and **3 real example job costs**; **link directly beside the Call CTA button on every service page**.
   - `/about` — Keep at root `/about` (never `/company/about/`), set `<title>` and `<h1>` to **`About [Exact Brand Name]`** (never bare *"About"* / *"About Us"*), and populate the **6 Verifiable Proof Blocks** in plain crawlable HTML (never image badges or PDFs): (1) exact founding year & years trading, (2) named staff/headcount + average years' experience, (3) plain-text insurance policy type + financial cap + statutory/license/registration numbers, (4) job-level customer reviews & mini-case studies with exact job and measurable outcome, (5) named awards/accreditations **hyperlinked directly to the external registry/listing** (preventing empty `[Brand] + awards` query fan-out backfire), and (6) a **2-sentence founder origin story**. Keep `/about` (external trust), `/faq` (audience qualification & objections), and `/brand-facts` SSOT cleanly separated with zero contradictory figures (`kb_get("seo.ai_search.about_and_faq_architecture")`).
   - `/team` — Real photographs and verifiable details of actual staff (LLMs and buyers verify who actually works there).
   - `/reviews` — Mirror Google + third-party directories (e.g., Which?, Checkatrade, Trustpilot) with **outbound links to the source profiles** (no `AggregateRating`/`Review` JSON-LD).
   - `/what-happens-when-you-call` — Who answers the phone, exact arrival window, and the engineer's first step on site.
   - `/contact` — Physical address, **real local phone** (never a tracking line replacing NAP), and **3P-identical operating hours** (matching GBP and all third-party directories identically — never claim `24/7` on `/contact` if directories say closed Sundays).

2. **Claims-vs-Proof Table (Replace Vague Marketing Adjectives with Verifiable Evidence):**

| Generic Claim (Ban) | Verifiable Proof (Require) |
| :--- | :--- |
| "Fast / 60-minute arrival" | **Last month's actual average arrival time** |
| "Clean & tidy engineers" | **3 real photos of completed, clean job sites** |
| "Fixed / transparent pricing" | **3 real example job prices** (e.g., burst pipe, blocked drain, boiler fault) |
| "Fully accredited" (footer logo/PDF) | **Registration or license number as indexable plain text** |

3. **Review Attribute Mining (1–3★ & Mixed-4★ Negative Neutralization):**
   - Extract `3–5` recurring positive customer strengths from 5★ reviews to anchor service-page proof blocks.
   - Mine **1–3★ and mixed-4★ reviews** (yours and local rivals') for negative LLM attributes (e.g., `"hidden fees"`, `"charged full hour for 5 minutes"`, `"no-show"`) and **explicitly neutralize each one** inside `/how-our-prices-work` and `/what-happens-when-you-call`.

4. **Dec 2026 Registry Claim-Mismatch Fixes (Registries Override Self-Claims):**
   - Live AI vetting (ChatGPT/Gemini) cross-checks Companies House, director histories, filing dates, Trustpilot, and scam checkers directly against website claims; failing 1 attribute triggers **exclusion, not demotion**.
   - **`sole_trader_to_ltd_gap`:** If the site claims "15 years' experience" while the Ltd company incorporated 2 years ago, explicitly state *"Trading since [Year]; incorporated as Ltd in [Year]"*, link directly to the **Companies House** profile, document the founder's career timeline on `/about`, and mirror `foundingDate`, `founder`, and `sameAs` in JSON-LD.
   - **`warranty_gt_company_age`:** Never offer a 10-year guarantee from a 2-year-old Ltd unbacked — either cap the guarantee to the entity's verifiable track record **or** back it with a **named insurance-backed guarantee provider** linked directly on the service page.
