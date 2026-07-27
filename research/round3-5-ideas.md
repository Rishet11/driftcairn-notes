# Round 3 — 5 ideas, data-business shape

Constraint: buyer already spends cash on a named line item, moat is hard-to-collect data (not code), work is ongoing. Research budget used: 0 WebSearch calls, 5 firecrawl searches (~10 credits), several free HN/Reddit API calls (Reddit blocked all requests with 403, unusable this round — noted so nobody retries it).

---

## 1. TenderPulse — government tender/RFP feed with AI bid-fit scoring

**RFS**: Data for the Real World

**WHO PAYS**: Business development manager / proposal lead at an MSME or mid-size firm that bids on government contracts. Budget line: "tender subscription" or "bid intelligence software."

**F1 PAIN EVIDENCE**: F1 FAIL — no linked verbatim complaint found this round (Reddit blocked, no HN presence for this buyer persona). Directional support only: multiple competing vendors exist and charge real money, which implies pain, but that's inference, not a quote.

**F2 BUDGET LINE — VERIFIED**: TenderDetail (India) prices enterprise tiers at ₹6 lakh–₹40 lakh/year (https://www.tenderdetail.com/, via firecrawl search). TenderTiger runs paid subscriptions (scribd pricing guide surfaced, https://www.tendertiger.com/). US equivalents: GovTribe $1,350–$5,500/year (sales-gated up to $25,000/year per fed-spend.com), HigherGov $500/year individual–$2,500/year team, GovTrove free tier + $30/month (https://govtrove.com/blog/govtribe-vs-govtrove.html). Real, large, provable budget line across two continents.

**F3 TRUST WALL**: None. Public tender data, no PII/PHI, no wallet, no prod repo access.

**F4 DISTRIBUTION**: MSME exporter/government-vendor Facebook and LinkedIn groups, r/govcon, GeM vendor forums — all reachable online this week.

**F5 NOT TAKEN — FAILS**: TenderTiger, TenderDetail, eProcure.gov.in (India); GovTribe, HigherGov, GovTrove, fed-spend.com (US). Some of these have run 15+ years and have real revenue at the price points above. This is not an empty category with a thin dev-tool wedge — it is a mature, multi-vendor, real-revenue market, which structurally means differentiation has to be substantial (AI bid-matching, cross-border coverage) to unseat anyone, and incumbents can and do add AI features fast (GovTrove already markets AI tools per the search results). **DEAD by F5.**

**F6 DEMO**: Would be filmable (dashboard showing a matched tender with AI-generated bid-fit score) but moot given F5.

**F7 COMPOUNDS**: Data itself (public tender listings) is not hard to collect — dozens of vendors already collect it. No genuine moat.

**SCORE: 3/10. VERDICT: DEAD.** Killed by: mature, multi-vendor, real-revenue incumbent market on two continents; nothing about AI matching is defensible enough to unseat them.

---

## 2. StorageSignal — self-storage & flex-industrial vacancy/rent data feed

**RFS**: Data for the Real World

**WHO PAYS**: Acquisitions analyst at a self-storage REIT or private buyer, or an independent underwriter. Budget line: "market data / comps subscription."

**F1 PAIN EVIDENCE**: F1 FAIL — no linked verbatim quote found this round. Found only industry content (PREA report noting self-storage is "under $90 billion" per Green Street Advisors, https://docs.prea.org/pub/E5378131-FA47-EB22-483F-D927B895B31C — this is a market-size citation, not a pain quote) and a G2 compare page for CoStar Real Estate Manager (https://www.g2.com/compare/costar-real-estate-manager-vs-yardi-breeze) that does not mention self-storage vacancy data specifically.

**F2 BUDGET LINE**: UNVERIFIED at a specific price this round. CoStar is broadly known to require sales-gated enterprise contracts (consistent with the G2 comparison page showing no public pricing), which is circumstantial evidence real budget exists but I did not source a dollar figure. Do not put a CoStar price in the application without a fresh primary-source check.

**F3 TRUST WALL**: None — public facility listings, rent data scraped from operator websites.

**F4 DISTRIBUTION**: r/realestateinvesting, self-storage investor Facebook groups, BiggerPockets — reachable, but this buyer typically wants either free (existing YouTube "hidden deals" creators already give this away, e.g. the self-storage starter-pack channel that surfaced in search) or enterprise-grade (CoStar), with a thin middle.

**F5 NOT TAKEN — LIKELY FAILS**: CoStar (dominant, self-storage coverage explicitly, https://www.costar.com/article/1180698715/a-look-at-self-storage-trends), Yardi Matrix, and Radius+ already sell self-storage-specific market data as an add-on to broader CRE platforms. This is a known, funded, incumbent-owned niche, not whitespace — I am relying on general market knowledge here (not a fresh citation) that Yardi Matrix and Radius+ compete in exactly this niche; flag as reasoned, not independently re-verified this round.

**F6 DEMO**: Filmable (map of self-storage facilities with live rent/vacancy overlay) but the niche looks owned.

**F7 COMPOUNDS**: Data is genuinely hard to collect (thousands of independent operator websites, no shared feed) and would compound as a historical rent index. That part is real. It just isn't unclaimed.

**SCORE: 4/10. VERDICT: DEAD (leaning).** Killed by: incumbent CRE data platforms (CoStar, Yardi Matrix, Radius+) already cover this specific niche as an extension of a much bigger, better-funded product. A solo founder cannot out-collect three funded incumbents in the same niche.

---

## 3. SafetyFeed — product recall & safety-alert data feed for small e-commerce brands

**RFS**: Data for the Real World / AI-Native Compliance Infrastructure

**WHO PAYS**: Compliance or operations manager at a small-to-mid e-commerce brand (Shopify/Amazon seller doing $1M–$50M revenue) who currently has no dedicated compliance headcount. Budget line: "product safety / compliance monitoring," paid self-serve (credit card), NOT the enterprise SaaS procurement motion that killed the earlier "AI-Native Compliance Infrastructure" idea in STATE.md — that idea died on 2-3 month enterprise procurement gates (SOC2, DPA) for a sole proprietor selling into large regulated buyers. This is the opposite buyer: an unregulated small brand buying a monitoring tool on a card, same motion as buying an SEO tool.

**F1 PAIN EVIDENCE**: F1 FAIL this round — no linked verbatim complaint sourced. Found only CPSC's own guidance pages (https://www.cpsc.gov/Business--Manufacturing/Online-Sellers-Safety-Guide, https://www.cpsc.gov/Business--Manufacturing/Online-Sellers-Safety-Guide/Common-Ecommerce-Safety-Violations) and a secondary source noting "most CPSC recalls are voluntary, meaning that CPSC cannot unilaterally remove unsafe products from the market without negotiation" (Consumer Federation of America, https://consumerfed.org/the-growing-challenge-of-e-commerce-and-product-safety/). This is a systemic pain description, not a first-person quote. Needs a real pain-quote pass (Shopify community forum, Amazon seller central, r/ecommerce) before this can be trusted.

**F2 BUDGET LINE — PARTIALLY VERIFIED**: Enterprise players exist (Enhesa, Compliance & Risks / C2P) but both are demo/quote-gated with no public self-serve price found this round — I could not source a dollar figure for either. That absence is itself informative: it means the entire category is enterprise-only today, and no self-serve tier exists for the SMB tier I'm targeting. Budget line existence is inferred from the existence of paid enterprise vendors, not confirmed at the SMB price point I'd charge. Flag as a real gap in verification.

**F3 TRUST WALL**: None. Public recall/safety databases (CPSC, EU Safety Gate/RAPEX successor, Health Canada) plus the seller's own product catalog (which they'd upload themselves, no prod access needed).

**F4 DISTRIBUTION**: Shopify App Store, r/ecommerce, r/FulfillmentByAmazon, Amazon Seller Central forums, small-brand operator Slack/Discord communities — all reachable online this week by an unknown solo founder, and this is a self-install/self-serve app-store motion, which fits F4 better than any dev-tool idea in prior rounds.

**F5 NOT TAKEN**: Enhesa and Compliance & Risks (C2P) are the closest funded competitors, but both sell managed enterprise compliance intelligence via sales demo, targeting large manufacturers/retailers with dedicated compliance teams, not $1-50M Shopify/Amazon sellers who currently have zero compliance tooling and would never survive an enterprise sales cycle. This is a real underserved tier, not a thin wedge on an existing product — worth stating plainly that this is inference from the absence of a public SMB tier, not a confirmed gap (an incumbent could ship a self-serve tier fast).

**F6 TWO-DAY DEMO**: Filmable artifact — upload a product catalog CSV, the tool cross-references against CPSC, EU Safety Gate, and Health Canada recall/hazard databases (scraped/ingested continuously) and flags any SKU whose category or component matches an active recall or safety alert, with a live alert feed for new recalls affecting the seller's category going forward. Camera sees: CSV in, flagged-SKU dashboard out, live "new recall matches your catalog" notification.

**F7 COMPOUNDS**: The data itself, government recall/safety notices, is scattered across dozens of country-specific portals (CPSC, EU Safety Gate, UK OPSS, Health Canada, Australia's Product Safety, etc.), each with different formats, no unified API, and constant new entries — genuinely ongoing collection work. It compounds moderately: more sellers using it means more mapped product-category-to-hazard-code pairs, improving match precision over time, though the network effect is weaker than a two-sided marketplace. A platform (Shopify, Amazon) could bundle a basic version, but Shopify has shown no signal of building country-by-country recall matching, and it is genuinely low-priority for them relative to core commerce features.

**SCORE: 6/10. VERDICT: ALIVE, but F1 is unverified — must run a real pain-quote search (Shopify community, Amazon seller forums, r/ecommerce) before committing.** Most likely killer: if no seller anywhere is on record complaining about recall/compliance headaches, the "pain" may be entirely manufactured from regulatory-risk logic rather than felt urgency, which would fail F1 for real.

---

## 4. BrandGuard Lite — self-serve counterfeit/brand-abuse monitoring for small D2C brands

**RFS**: Data for the Real World / AI-Native Compliance Infrastructure

**WHO PAYS**: Founder or brand manager at a small D2C brand ($500K–$20M revenue) selling on Amazon/Shopify. Budget line: "brand protection."

**F1 PAIN EVIDENCE — PARTIALLY VERIFIED**: Real complaint found, but it cuts against the naive framing: a seller on r/FulfillmentByAmazon reports "This weekend, one of my products was removed for a 'counterfeit violation' filed by RedPoints on behalf of the company that the product was compatible with" (https://www.reddit.com/r/FulfillmentByAmazon/comments/lvhmxq/compatible_with_products_countering_counterfeit/). A second thread, surfaced via firecrawl search, is titled "Red Points Brand Protection Unethical Amateurs" on Amazon's own seller forum (https://sellercentral.amazon.com/seller-forums/discussions/t/e985e57b-e8be-418c-b8c8-b9e027c2f449), alleging Red Points files takedowns "without actually check[ing] with the brand to confirm it is counterfeit." This is real, dated, linked pain — but it's pain from sellers being wrongly flagged by an existing vendor, not pain from brand owners lacking monitoring. It's evidence the category is real and contentious, not direct evidence of unmet demand.

**F2 BUDGET LINE — VERIFIED**: Red Points (https://www.redpoints.com/pricing/) confirmed flat-fee pricing model with tiers (Self-Serve, Starter, Professional, Enterprise) but pricing itself is "Request Pricing" for all but the lowest self-serve tier — no public dollar figure captured this round. Real budget line exists and Red Points explicitly offers a "Self-Serve" tier, meaning the SMB self-serve segment is not whitespace, it's already served by the market leader.

**F3 TRUST WALL**: None for the monitoring product itself (scanning public marketplace listings). Filing takedowns would require brand's trademark registration info, still not PII/PHI/wallet-tier.

**F4 DISTRIBUTION**: r/FulfillmentByAmazon, r/shopify, Amazon Seller Central forums, Shopify App Store — reachable this week.

**F5 NOT TAKEN — RISK, NOT DEAD**: Red Points and Marqvision are funded, established, and Red Points already explicitly markets a "Self-Serve" tier per its own pricing page. This directly undercuts the "underserved SMB self-serve" thesis for idea 4 — the market leader already ships that tier. Differentiation would have to be price or AI-native speed, not tier-gap. Real risk of DEAD once actual Red Points self-serve pricing is obtained; could not verify the price this round.

**F6 TWO-DAY DEMO**: Filmable — enter a brand name + product images, tool continuously scans Amazon/AliExpress/Shopify storefronts for matching/near-duplicate listings using image + text similarity, dashboard shows flagged listings with confidence score and seller info.

**F7 COMPOUNDS**: Scanning at scale against sites that actively resist scraping (Amazon, AliExpress) is genuinely ongoing, adversarial work, and each confirmed takedown improves the match model. Real moat characteristics, but the incumbent already has years of head start on exactly this data.

**SCORE: 5/10. VERDICT: ALIVE but weak — needs Red Points' actual self-serve price before going further.** Most likely killer: if Red Points' self-serve tier is priced low and already serves this exact segment, this fails F5 outright.

---

## 5. ZoneWatch — zoning & land-use change alerts for land investors/developers

**RFS**: Data for the Real World

**WHO PAYS**: Independent land investor, small developer, or acquisitions associate. Budget line: none confirmed — this would be a new spend category, which is itself a red flag.

**F1 PAIN EVIDENCE**: F1 FAIL — no linked quote found. Search returned only government fee schedules (Miami zoning fees $500 pre-application, https://www.miami.gov/Planning-Zoning-Land-Use/View-Zoning-Fees; Shelby County TN fee schedule; Indianapolis land-use petition page) — these are process costs paid TO government, not evidence anyone would pay a third party for change alerts.

**F2 BUDGET LINE**: NOT VERIFIED. No specific paid "zoning alert" vendor with public pricing was found this round.

**F3 TRUST WALL**: None — public county planning/GIS data.

**F4 DISTRIBUTION**: r/realestateinvesting, BiggerPockets — reachable, but see F1/F2.

**F5 NOT TAKEN**: Reasoned, not freshly re-verified this round: Regrid (parcel/zoning data platform) and Reonomy (CRE ownership/zoning intelligence) are established, funded players already aggregating parcel-level zoning data nationally. Zoneomics sells a zoning-data API specifically. This is general market knowledge from before this session, flagged here as unverified-this-round rather than fabricated — do not cite specifics about their funding or revenue without a fresh check.

**F6 DEMO**: Filmable in concept (map with zoning-change pins) but rests on an unconfirmed budget line.

**F7 COMPOUNDS**: The data (county zoning/planning portals, thousands of independent, non-standardized sites) is genuinely hard to collect and would compound as a change-history index. The collection difficulty is real; the paying customer is not confirmed.

**SCORE: 3/10. VERDICT: DEAD.** Killed by: no confirmed budget line for "alerts" specifically (only process fees paid to government), and the parcel/zoning data category already has funded incumbents (Regrid, Reonomy, Zoneomics) by general market knowledge, unverified this round.

---

## Summary table

| Idea | RFS | Score | Verdict | Killed by |
|---|---|---|---|---|
| TenderPulse | Data for Real World | 3/10 | DEAD | Mature, multi-vendor, real-revenue incumbents on two continents (TenderTiger, TenderDetail, GovTribe, HigherGov, GovTrove) |
| StorageSignal | Data for Real World | 4/10 | DEAD | CoStar, Yardi Matrix, Radius+ already own self-storage market data as a niche extension |
| SafetyFeed | Data for Real World / Compliance | 6/10 | ALIVE (F1 unverified) | Needs a real pain quote before trusting; enterprise incumbents (Enhesa, C2P) don't serve the SMB self-serve tier, but that gap is inferred, not confirmed |
| BrandGuard Lite | Data for Real World / Compliance | 5/10 | ALIVE (weak) | Red Points already advertises a "Self-Serve" tier — undercuts the whitespace thesis pending its actual price |
| ZoneWatch | Data for Real World | 3/10 | DEAD | No confirmed budget line for alerts specifically; funded parcel/zoning incumbents (Regrid, Reonomy, Zoneomics) by prior general knowledge, unverified this round |

## Ranking and bet

1. **SafetyFeed** (6/10) — bet this one, conditionally. It has the cleanest structural fit: buyer is unregulated SMB (avoids the enterprise-procurement death that killed the earlier compliance idea), self-serve distribution via Shopify App Store is real and reachable, the data (scattered country-by-country recall/safety portals) is genuinely hard to collect and gets harder to fake as coverage grows, and no self-serve competitor was found. The single blocking gap: **F1 pain evidence is unverified.** Before writing any application copy, run a targeted pain-quote search (Shopify community forums, Amazon Seller Central, r/ecommerce, r/shopify) for sellers specifically complaining about recall exposure, chargebacks from unsafe products, or compliance overhead. If that search comes back empty, downgrade this to DEAD — a compliance product without felt pain is a thesis, not a business, exactly the F1 standard this project has enforced all along.
2. **BrandGuard Lite** (5/10) — second choice, but get Red Points' actual self-serve price first. If it's cheap and already targets this exact segment, kill it immediately.
3. TenderPulse, StorageSignal, ZoneWatch — DEAD, do not revisit without new information that changes the crowding picture.

## What's still unverified and must not go in the application yet
- Any CoStar, Red Points, Enhesa, or C2P dollar price beyond what's quoted above with a URL.
- Any first-person pain quote for SafetyFeed or ZoneWatch (none found this round).
- Regrid/Reonomy/Zoneomics funding and feature claims (stated from prior general knowledge, not re-verified this session).
