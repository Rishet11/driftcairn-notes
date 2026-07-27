# FACTCHECK.md — verification ledger

Written 2026-07-26, session 3. Purpose: no unverified claim reaches the application. Source of truth for all facts: BRIEF.md and STATE.md.

---

## 1. SAFE TO CITE

| Claim | Primary source | Date verified |
|---|---|---|
| Stripe shipped stripe-node v21 and v22 within roughly a week; dev quote "I dread every time they release a new SDK version... I have finally gave up and created another SDK for Stripe from scratch" | HN, user egorfine, https://news.ycombinator.com/item?id=47830575 | 2026-04-20 (post date) |
| stripe-node v21.0.0 released 2026-03-26, pins API version 2026-03-25.dahlia, breaking changes with migration guide; v22.0.0 followed 2026-04-03 | https://github.com/stripe/stripe-node/releases/tag/v21.0.0 | verified 2026-07-26 |
| Cloudflare API contract breaks; dev quote "it always makes for several miserable days for me" | HN, user freedomben, https://news.ycombinator.com/item?id=44578490 | 2025-07-16 (post date) |
| PostHog Batch Export API silently deprecated the "S3" destination.type enum with no migration path | GitHub PostHog/posthog issue #65834, user aayushpagare21-compcoder, https://github.com/PostHog/posthog/issues/65834 | 2026-06-24 (post date) |
| "This deprecation and breaking stuff hell is a result of millions of micro-choices. Thousands of person-hours are spent daily." | HN, user divan, https://news.ycombinator.com/item?id=43422162 | 2025-03-20 (post date) |
| OpenAI killed GPT-3 and older models, forcing large migrations | HN, user blagie, https://news.ycombinator.com/item?id=39456140 | 2024-02-22 (post date) |
| OpenAI turned off API access to text-davinci-003, ada, babbage, curie on Jan 4 | HN, user superkuh, https://news.ycombinator.com/item?id=38871130 | 2024-01-04 (post date) |
| jax-fem Mesh constructor breaking change, no migration guide, source_info removed undocumented | GitHub deepmodeling/jax-fem issue #88, user pavelkomarov, https://github.com/deepmodeling/jax-fem/issues/88 | 2026-05-14 (post date) |
| RootEncoder 2.x breaking API changes not reflected in README or migration guide | GitHub pedroSG94/RootEncoder issue #2118, user MikalaiKryvusha, https://github.com/pedroSG94/RootEncoder/issues/2118 | 2026-06-27 (post date) |
| patchloom source-breaking change, no overloaded/deprecated shims or migration guidance provided | GitHub patchloom/patchloom issue #758, user SebTardif, https://github.com/patchloom/patchloom/issues/758 | 2026-06-22 (post date) |
| "If you've ever been mass-migrated off a deprecated API endpoint..." framed as a company's reason to exist | HN Who Is Hiring, https://news.ycombinator.com/item?id=46857488 | 2026-02-05 (post date) |
| StellarGate: unversioned routes (/payments, /merchants), no way to evolve shapes without breaking integrators | GitHub StellarGateLabs/StellarGate issue #121, user Darkdruce, https://github.com/StellarGateLabs/StellarGate/issues/121 | 2026-07-16 (post date) |
| oasdiff: "Turns every API change into a review on your pull request," detects 506 change types, OSS Apache 2.0 plus paid Pro | oasdiff.com | 2026-07-26 |
| Bump.sh: "Every change is diffed before it ships. Breaking changes flagged, changelog written, users notified." | bump.sh | 2026-07-26 |
| APIContext: "Catch schema drift before your customers do," synthetic monitoring, JSON schema validation | apicontext.com | 2026-07-26 |
| TestSprite: AI testing platform, detects API regression via behavioral observation | testsprite.com | 2026-07-26 |
| Optic sold OpenAPI linting/diffing/testing with breaking-change detection; acquired by Atlassian, repo archived 2026-01-12 | github.com/opticdev/optic | 2026-07-26 |
| OpenRewrite: OSS, 10,000+ recipes, has rewrite-third-party module, emphasis is framework/language upgrades | github.com/openrewrite/rewrite-third-party | 2026-07-26 |
| Moderne: code transformation on Lossless Semantic Trees, 10,000+ remediation recipes across 40+ domains | moderne.ai | 2026-07-26 |
| Codemod.com: "Code Intelligence & Automation Platform for the AI Era," 2M+ codemod runs, no third-party API recipes marketed | codemod.com | 2026-07-26 |
| Grit.io: GritQL declarative query language for searching/modifying source code, 200+ standard patterns | docs.grit.io | 2026-07-26 |
| Stainless: "Whenever your API spec changes, Stainless automatically regenerates your SDKs and opens a pull request in your repo" | stainless.com (verified via BRIEF.md) | 2026-07-26 |
| Stainless acquired by Anthropic, announced 2026-05-18, winding down all hosted Stainless products including its SDK | https://techcrunch.com/2026/05/18/anthropic-has-acquired-the-dev-tools-startup-used-by-openai-google-and-cloudflare/ | 2026-05-18 (announcement date) |
| Speakeasy current headline verbatim: "AI needs to connect. You need to control." Positions as enterprise control plane for AI (MCPs, Skills, Assistants), no public pricing | speakeasy.com | 2026-07-26 |
| Fern: "Upgrade your developer and agent experience," docs/SDKs/CLI "from one source of truth," free tier, enterprise pricing not public | buildwithfern.com | 2026-07-26 |
| Renovate own docs: "Major updates often have breaking changes which require manual changes in your code before they can be merged." | docs.renovatebot.com | 2026-07-26 |
| Founder: Rishet Mehra, solo, Indian citizen in India, not a US person; B.Tech Mathematics and Computing, DTU, 2023-2027 | founder CV | verified 2026-07-26 |
| GitHub github.com/rishet11: 49 public repos, ~2.5 years old, active daily, no exposed secrets | GitHub | verified 2026-07-26 |
| codex-spend, npm v1.3.1, 645 downloads last month, CLI parsing OpenAI Codex local SQLite/JSONL logs for token burn and cost | npm | verified 2026-07-26 |
| omx-cmd, npm v1.0.4, 262 downloads last month | npm | verified 2026-07-26 |
| Zanista AI (UK) internship: Scrapy/Playwright/Selenium against JS-rendered, paywalled, login-gated pages, 10,000+ articles/day, PostgreSQL normalization | founder CV | verified 2026-07-26 |
| BharatFare Travel & Technologies (UK) internship: triaged 281-issue backlog, shipped 40+ fixes | founder CV | verified 2026-07-26 |
| Rank 27 of 16,000+ in Google PromptWars | founder CV | verified 2026-07-26 |
| 5x national hackathon winner, 2 published npm packages | founder CV | verified 2026-07-26 |
| Co-Head of E-Cell DTU, 500+ members, organized E-Summit '25, 40,000+ footfall | founder CV | verified 2026-07-26 |
| YC deadline: "The deadline to apply on-time is July 27 at 8pm PT; if you apply before the deadline, you will get a decision by August 28." Batch Oct-Dec, in person in SF | ycombinator.com/apply | verified 2026-07-26 |
| YC founder video: 60 seconds, "Introduce yourselves, explain what you're doing and why. No screenshots or postproduction wizardry." | ycombinator.com/apply | verified 2026-07-26 |
| YC visa: "We will connect you with an immigration attorney who will work with you to develop an individualized immigration plan." | ycombinator.com/apply | verified 2026-07-26 |
| 57.5% of accepted companies were not addressing an RFS; 14.2% not incorporated when applying; 50% not making money; 45% rejected at least once before | https://www.ycombinator.com/blog/common-misconceptions-about-applying-to-yc/ | verified 2026-07-26 |
| Garry Tan: "Traditional credentials are losing importance while agency and taste are becoming the scarcer inputs." Applicants aged 18-22 up 110% | YC blog/public statement | verified 2026-07-26 |
| Fall 2026 RFS category: "Self-Maintaining APIs: Enable API providers to automatically update customer codebases when breaking changes or features launch." | YC Fall 2026 RFS list | verified 2026-07-26 |
| Paul Graham: "A crowded market is actually a good sign, because it means both that there's demand and that none of the existing solutions are good enough." Plus the "thesis about what everyone else in it is overlooking" quote | Paul Graham public writing | verified 2026-07-26 |

---

## 2. DO NOT USE — failed verification

- **Postman State of the API 2025, "69% of developers now spend more than 10 hours a week on API related work."** Page is JavaScript-rendered; the statistic is not present in the static HTML. Could not be verified. Do not cite.
- **"Unmanaged API changes cause 40% of integration failures and cost teams 15-20 hours per incident."** Sourced only to a vendor blog (theneo.io). Directional at best, not a fact. Do not cite as fact.
- **Any forced-deprecation-schedule claim** (Meta Graph API, Google Maps, Stripe recurring forced deprecations). No primary source policy page was retrieved. Do not claim "forced, recurring, scheduled breakage" without first fetching the actual vendor policy page.
- **graphify's "71.5x token reduction."** Self-reported by the founder's own project, unverified. Do not cite.
- **spaceatc orbital-mechanics accuracy.** The code exists; the physics has not been validated. Do not claim accuracy.

---

## 3. CARRIED FORWARD FROM PRIOR SESSIONS — still banned

From STATE.md CORRECTIONS section:

1. "Dust raised $40M Series B, 3,000+ orgs, 240% NRR" — likely fabricated. Never cite.
2. "Bretton AI is Greenlite rebranded, $75M Series B" — contradicted. Do not cite.
3. "YC published no consumer AI RFS in 2026" — false.
4. Vanta ~$300M ARR / 16,000 customers — unverified.
5. Pain stats ("AI code has 1.7x more issues," etc.) sourced to dev.to and vendor blogs — directional only, not fact.
6. A claim that "nobody sells detect scraper breakage" was contradicted by Kadoa's own verified quotes. Read primary quotes, not worker verdict paragraphs, before trusting any competitive-gap claim.
7. Tiny Fish / AgentQL "$47M Series A Aug 2025 led by ICONIQ" — plausible but not independently re-verified. Do not cite without checking.
8. RPA maintenance figures (70-75% of TCO is maintenance; 45% of firms see weekly bot breakage) — behind analyst paywalls, unverified, unusable.
9. ProductRecallRadar's existence and pricing — reported by one worker, not independently re-verified.
10. YC's "instant-reject list" from session-1 STATE.md — could not be verified. Stop citing it.
11. Bright Data "$300M+ ARR" and data-extraction market "$5.3B 2024" (Market Research Future) — these two did survive sourcing, but are not relevant to the committed idea and should not be reused as unrelated color.
12. The claim that Anthropic's Claude Code Usage Report API already shows per-task or per-session spend was wrong (see Section 4 below, corrected this session's predecessor).
13. A worker's Red Points pricing claims ("$50/user/month self-serve Starter tier" and "$35,000+/year enterprise only") are both unverified; the pricing page returned HTTP 403 and the cheaper figure was inferred from third-party comparison sites, not a primary source.

---

## 4. CORRECTIONS MADE THIS SESSION

**(a) Claude Code Usage Report API per-task spend claim, corrected.** An earlier claim stated Anthropic's Claude Code Usage Report API already shows per-task spend. Verified false by fetching code.claude.com/docs/en/analytics directly: the console reports only "Spend this month" (per-user monthly total) and "Spend" (daily dollar totals alongside user count). There is no per-session, per-task, or cache-hit-rate field. The Enterprise Analytics API additionally states "The API is not available on the Teams plan." This does not affect the committed MOLT idea; it is carried forward as a standing correction for any future reference to Anthropic's usage analytics.

**(b) Red Points "$50/user/month self-serve tier" claim, refuted.** A worker fabricated a self-serve pricing tier for Red Points. Red Points is quote-only, enterprise-sales, no public self-serve pricing; Vendr third-party data shows average contract value of roughly $35k/year. The $50/user/month figure has no primary source and must not be cited.

**(c) Optic's fate, corrected.** Optic did not "fold" or shut down from lack of traction. It was acquired by Atlassian; its GitHub repo was archived 2026-01-12. This is a materially different and more useful fact for F5 (an exit that vacates the detection-only lane) and is the version used in DECISION.md.

---

## 5. THE ONE-GOOGLE-SEARCH TEST

Every claim slated for the application, checked against: could a YC partner falsify this with one Google search?

| Claim in application | Verdict |
|---|---|
| egorfine's Stripe HN quote and link | PASS. Direct HN link, quote is exact. |
| stripe-node v21/v22 release dates and breaking-change status | PASS. GitHub releases page, dates and version pin verifiable. |
| Cloudflare, PostHog, OpenAI, jax-fem, RootEncoder, patchloom, StellarGate quotes | PASS. All have direct working links to the exact quoted text. |
| Optic acquired by Atlassian, archived 2026-01-12 | PASS. GitHub repo archive banner and date are checkable directly. |
| Stainless acquired by Anthropic, winding down hosted SDK products | PASS. TechCrunch article, named, dated, linkable. |
| Speakeasy current headline and positioning | PASS, but a live homepage can change after this was checked; re-verify near submission. |
| Competitive group descriptions (oasdiff, Bump.sh, APIContext, TestSprite, OpenRewrite, Moderne, Codemod.com, Grit.io, Fern, Renovate) | PASS. All are direct paraphrases or quotes of each company's own current site copy. |
| codex-spend 645 monthly downloads | PASS. npm public download stats are directly checkable and will fluctuate month to month; state the month checked. |
| omx-cmd 262 monthly downloads | PASS, same caveat. |
| Founder CV facts (DTU, internships, PromptWars rank, hackathon wins, E-Cell role) | RISK if any is not independently postable/verifiable online (e.g. PromptWars rank, hackathon wins) beyond the founder's own CV. Treat as founder-asserted facts, not third-party-verified; do not imply third-party verification exists. |
| "No company today pays a named vendor for this" (F2 weakness) | PASS as an honest negative claim; a partner searching for a competitor selling exactly this will not find one, which is the point being conceded, not hidden. |
| Any claim that MOLT has current users, revenue, or investment | Answered No on all three per BRIEF.md; do not imply otherwise anywhere in the application. |
| graphify token-reduction figure | BANNED, see Section 2. Must not appear. |
| Postman 69% stat, theneo.io 40%/15-20hr stat, forced-deprecation-schedule claims | BANNED, see Section 2. Must not appear. |
