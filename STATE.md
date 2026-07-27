# STATE.md — YC Fall 2026, session 2 handoff

Rewritten 2026-07-26. Read this fully before proposing anything. It supersedes the session-1 STATE.md.

## Deadline and batch

- **Deadline: July 27 2026, 8:00 PM PT = July 28 08:30 IST.** Roughly 30-36 hours left at time of writing.
- **Batch: Fall 2026. FOUNDER DECIDED THIS EXPLICITLY.** The real form offers "Fall 2026" or "a batch after
  Fall 2026" (Winter 2027 / Spring 2027 / Summer 2027). There is NO Fall 2027 option. Fable recommended
  deferring to Summer 2027 because the founder is enrolled at DTU until 2027; **the founder overrode that and
  chose Fall 2026.** Do not re-litigate. The form's batch radio currently sits on "A batch after Fall 2026"
  and MUST be flipped to Fall 2026 before submitting.
- Batch runs Oct-Dec 2026, in person in San Francisco (weekly dinners, partner office hours, Demo Day).
  Founder's position, verbatim: "if it reallly wants me offline, i will try to be there". So the location
  answer is: relocate to SF for the batch, defer a semester at DTU. Founder has NOT firmly committed to a
  leave of absence; do not overclaim it.

## THE BIGGEST CORRECTION FROM SESSION 2: the F5 filter was wrong

Session 1 and early session 2 applied F5 as "if a funded company already does this, the idea is dead."
**That standard is wrong and it killed ideas it should not have.** Verified evidence:

- Paul Graham, "How to Get Startup Ideas", verbatim: *"A crowded market is actually a good sign, because it
  means both that there's demand and that none of the existing solutions are good enough."* Also: *"You don't
  need to worry about entering a 'crowded market' so long as you have a thesis about what everyone else in it
  is overlooking."*
- YC funds direct competitors in consecutive batches. Web scraping / web data alone: Firecrawl (S22),
  Bytebot (S21), Reworkd (S23), Riveter (F24), Interfaze (S26).
- No YC policy against funding competitors could be found.
- Could NOT verify an official YC list of rejection reasons. The "instant-reject list" cited in session-1
  STATE.md is UNVERIFIED; stop treating it as fact.

**THE CORRECTED F5 TEST (use this one):** not "does a competitor exist" but *"if I described my exact pitch
sentence to the named competitor's team, would they say 'yes, that's us' or 'huh, we don't do that'?"*
An idea needs a differentiation thesis, not an empty field.

**See `REVIVE.md`** for the full triage of which kills were F5-only and are worth re-testing, with the
research plan for each. Under the corrected standard, Fable said these are revivable: (a) scraper/agent drift DIAGNOSIS (not
auto-repair, since Kadoa owns auto-repair verbatim), (b) agentic-commerce readiness audit (one young
competitor, Asva AI, is not a crowded no). Do NOT revive: MCP security scanning (5 shippers), auto-PR client
regeneration (Speakeasy/Stainless/Fern's literal core business), bot-vs-human verification (Cloudflare +
HUMAN own the primitive).

## FOUNDER PROFILE (now verified from the actual CV PDF and GitHub, not assumed)

- Rishet Mehra. Solo. Indian citizen in India, NOT a US person. [redacted-email], [redacted-phone].
- **B.Tech Mathematics and Computing, Delhi Technological University, 2023-2027. Currently a student.**
- GitHub: github.com/rishet11 — 49 public repos, account ~2.5 years old, active daily, no exposed secrets,
  no misleading READMEs, clean. Major projects ~30 commits each (1-2 months of real work per project).

**Verified shipped work with real numbers (checkable by a YC partner in seconds, safe to cite):**
- **codex-spend** (npm, v1.3.1): CLI that parses OpenAI Codex's LOCAL SQLite databases and streamed JSONL
  logs to report token burn and cost, factoring prompt-caching discounts, handling multiple undocumented
  Codex storage-format variations. **645 downloads last month.**
- **omx-cmd** (npm, v1.0.4): file conversion CLI. **262 downloads last month.**
- **spaceatc**: multi-agent LangGraph system for satellite collision avoidance. SGP4 orbital mechanics,
  YOLO26 vision, human-in-the-loop approval checkpoints, state persisted to SQLite, deterministic safety
  validation. Live demo on Hugging Face.
- **VidWise AI**: retrieval pipeline over YouTube transcripts (FAISS, context compression, MultiQuery),
  eval metrics to DuckDB, retrieval-drift tracking on a Streamlit dashboard, RAGAS. Includes an MCP server.
  Live demo on Hugging Face.
- **LeadPilot**: multi-source scraping (Google Maps, company sites, Instagram) via Apify + BeautifulSoup with
  Gemini filtering, 5,000+ heterogeneous records normalized/deduplicated/enriched, cron automation.
- **graphify**: a Claude Code skill building knowledge graphs from code/PDFs/images.

**Employment:**
- AI R&D Intern, Zanista AI (UK), Jul-Sep 2025. Scrapy/Playwright/Selenium scrapers against JS-rendered
  pages behind paywalls and login/auth, handling rate limits, retries, HTTP status-code edge cases,
  **10,000+ articles/day**. Regex and custom parsers over messy HTML and inconsistent JSON, dedup and
  normalization into PostgreSQL; schema validation plus retry logic "cut manual cleanup to near zero".
  LLM pipelines (summarization, NER, sentiment, topic clustering) on the cleaned corpus.
- UI/UX & Web Dev Intern, BharatFare Travel & Technologies (UK), Nov 2025-Jan 2026. Triaged a 281-issue
  backlog, shipped 40+ fixes.

**Achievements:** Rank 27 of 16,000+ in Google PromptWars (national Google AI competition). 5x national
hackathon winner. 2 published npm packages. **Co-Head of E-Cell DTU (500+ members), organized E-Summit '25
(40,000+ footfall)** — this is a real distribution asset and was wrongly treated as nonexistent all of
session 1.

**Constraints:** no cofounder, no capital, no revenue, no legal entity, no users of the pitched product, no
hardware, no enterprise sales ability, no regulated-industry access, quota-constrained on AI tooling.

**Directions the founder SAID he wants to work on (all three):** AI agent infra/tooling; scraping and web
data at scale; multi-agent systems with human approval gates.

**DO NOT CLAIM:** graphify's "71.5x token reduction" (self-reported, unverified). Orbital-mechanics accuracy
in spaceatc (code exists, physics not validated).

## THE LEADING IDEA (as of handoff): "Agent Action Gate"

Derived from the founder's own work rather than from the RFS page, which is why it is the first candidate in
36 with genuine private information behind it. Fable identified the seam: the founder independently built
BOTH halves already — Codex-spend parses agents' local execution traces in undocumented formats, and
SpaceATC implements a human approval gate plus a deterministic safety check before an autonomous system acts.

**Pitch:** a local, opt-in interceptor between AI coding/browser agents (Claude Code, Codex, Cursor,
browser-use) and the destructive or expensive actions they are about to take. Deterministic policy checks
(not model judgment), human approval required above configurable thresholds (force-push, `rm -rf`, dropping a
database, prod deploy, spend over $X), cost and risk logged per action, full audit trail.

**Why it is not HUMAN Security's "Verified AI Agent"** (which killed an earlier idea): that proves an agent is
non-human to a third party. This controls what an authorized, KNOWN agent is allowed to do. Circuit breaker,
not identity check.

**STATUS: DEAD. Scored 1/10 by the adversarial refuter. Full evidence in
`research/refute-agent-action-gate.md`.**

Killed by two findings:
1. **Claude Code's `PreToolUse` hook already does this natively**: deterministic blocking via
   `permissionDecision: deny`, support for HTTP callouts to an external policy service, and org-wide
   `permissions.allow / ask / deny` rules. Cursor ships allowlists; Codex ships sandbox and approval modes.
2. **The exact pitch, dashboard included, is already free OSS.** `mafiaguy/claude-security-guardrails`:
   "uses PreToolUse/PostToolUse hooks to automatically scan and block dangerous operations... Includes a
   real-time React dashboard." Seven more near-identical repos surfaced from a single GitHub API search.

The pain IS verified real (HN quotes about Claude Code deleting a database; Replit's July 2025
production-database-deletion incident, primary source The Register). It simply got absorbed by native
platform features and hobbyist OSS within one release cycle, and no buyer was identified who would pay for
what developers already give away. Closest funded competitor is Permit.io, but it targets app-embedded
agents rather than local CLI tools, which does not rescue the idea given the OSS saturation.

**Lesson for the next session: this is the FOURTH idea killed by "Anthropic/the platform ships it free."
F7, not F5, is the filter that kills things in this space. Any future agent-tooling idea must answer F7
FIRST, before any other research is spent on it.**

**Runner-up, weaker:** pure agent cost observability. Came back ALIVE but dying — Anthropic already shipped a
Claude Code Usage Report API showing per-user daily spend; Cursor Enterprise exposes per-event APIs; Vantage
added Anthropic/Cursor integrations. None yet do per-TASK or per-AGENT-RUN cost ("Bob's refactor cost $47"
rather than "Bob spent $200 this week"), but the worker put ~80% odds on Anthropic closing that by Q1 2027.
Treat cost as a FEATURE of the gate, not the product.

## THE SEVEN FILTERS, as corrected

- **F1 PAIN EVIDENCE**: real, quoted, linked 2025-2026 complaints. Not a thesis, not an analogy.
- **F2 EXISTING BUDGET LINE**: someone already spends money on this under a name you can identify.
- **F3 NO TRUST WALL AT STEP ONE**: no production repo write access, wallet keys, PII, PHI, or regulated data
  handed to an unknown foreign vendor.
- **F4 SELF-SERVE DISTRIBUTION**: first ten users reachable online this week, named specifically. NOTE: E-Cell
  DTU (500+ members) and the founder's existing npm users are real assets here.
- **F5 DIFFERENTIATION THESIS** (CORRECTED, see above): not "no competitor exists", but "would the named
  competitor's team say 'that's us' or 'we don't do that'".
- **F6 TWO-DAY DEMO**: a filmable working artifact. Founder says he can ship one in ~2 days.
- **F7 COMPOUNDS**: credible reason it is not bundled free within a year. This is now the filter that kills
  most things, not F5. Anthropic/OpenAI/GitHub/Cloudflare/AWS bundling has killed 4+ ideas.

## THE 36 DEAD IDEAS

Full detail with kill evidence is in `ideas.csv` (37 rows). Grouped causes:

- **Killed by a named funded incumbent**: scraper/browser-agent self-healing (Kadoa, verbatim double-verified:
  "When a workflow breaks, Kadoa detects it and fixes the code automatically"); auto-PR fixes for broken API
  consumers (Speakeasy/Stainless/Fern); docs for coding agents (Context7, DeepWiki, Ref.tools, GitMCP); API
  schema drift (APIContext markets "catch schema drift before your customers do"; Optic folded); document
  extraction (Reducto, LlamaParse, Unstructured.io); recall monitoring (ProductRecallRadar, EUR 49-199/mo);
  counterfeit monitoring (Red Points); permit data (Shovels.ai, ATTOM, CoreLogic); tender feeds (TenderTiger,
  GovTribe, HigherGov); zoning (Regrid, Reonomy, Zoneomics); self-storage (CoStar, Yardi, Radius+); MCP
  security scanning (mcp-scan/Invariant, Agent Shield, protect-mcp, mcp-shield, ClawSecure); auto-apply jobs
  (LazyApply 10,000+ users, Jobright); bot-vs-agent verification (Cloudflare Web Bot Auth, HUMAN Security);
  multiplayer agent sessions (Charlie Labs, Cyrus, Wolf, Grov, Centaur, Collaborate.dev); support-agent
  multiplayer (Decagon, Sierra, Intercom Fin); negotiation (Pactum AI, Kudos); agentic-commerce audit (Asva AI).
  **NOTE: several of these deserve re-examination under the corrected F5 standard.**
- **Killed by platform bundling (F7)**: MCP testing/CI/conformance, twice (Anthropic ships MCP Inspector free,
  10k+ stars, owns the spec); cloud-spend auto-kill (AWS Cost Anomaly Detection free); micro-SaaS
  decommissioning (Lovable/Bolt/Replit).
- **Killed because the source data was a free official API**: recall monitoring (CPSC Recalls API, FDA, EU
  Safety Gate all free, public, unauthenticated).
- **Killed by no budget line (F2)**: everything MCP (entire ecosystem is free and OSS).
- **Killed by no pain evidence (F1)**: agent-to-agent crypto accounting (zero real volume); agent payment risk
  screening; bot-flood defence for resellers (floods verified real, zero quotes wanting a tool); fleet
  maintenance for AI-built apps (rested on a WordPress-retainer analogy); disconnected-compute scheduler.
- **Killed on founder constraints**: US defense/ITAR (twice); anything needing capital, hardware, enterprise
  sales, or US regulated-industry access; consumer (no distribution); education (Khanmigo ~15% engagement,
  COPPA); eldercare (~90% of revenue models depend on Medicare Advantage/employers/agencies).

## THE REAL APPLICATION FORM

Transcribed verbatim in `research/yc-form-actual.md`. Key facts:
- **Only ONE hard character limit exists: the 50-character company description.** Everything else is free text.
- The **founder profile is a SEPARATE form** ("Profile incomplete" on the main form) and has NOT been captured.
  The next session must ask the founder to paste it. It normally holds the background questions.
- Session 1's reconstructed question list was wrong: there is no "one metric you focus on" question and no
  explicit "who are your users" question.
- Two uploads: required 1-minute founder video (100MB) and optional demo (3 min, 100MB).
- High-leverage field: *"If you had any other ideas you considered applying with, please list them. One may be
  something we've been waiting for. Often when we fund people it's to do something they list here and not in
  the main application."* **The 36 killed ideas are a genuine asset for this field.**
- Honest answers required: are people using your product = No for the pitched product (but codex-spend has 645
  monthly downloads); revenue = No; legal entity = No; investment = No; fundraising = No.

## CORRECTIONS: known fabrications and unverified claims

Do not reuse. Every agent claim needs verification.

From session 1:
1. "Dust raised $40M Series B, 3,000+ orgs, 240% NRR" — likely FABRICATED. Never cite.
2. "Bretton AI is Greenlite rebranded, $75M Series B" — CONTRADICTED. Do not cite.
3. "YC published no consumer AI RFS in 2026" — FALSE.
4. Vanta ~$300M ARR / 16,000 customers — UNVERIFIED.
5. Pain stats (AI code has 1.7x more issues, etc.) sourced to dev.to and vendor blogs — directional only.

New in session 2:
6. **Three separate workers overstated an open gap and were contradicted by verified evidence.** One claimed
   "nobody sells detect scraper breakage" while Kadoa's verified quotes say otherwise. **Read workers' primary
   quotes, not their verdict paragraphs.**
7. Tiny Fish / AgentQL "$47M Series A Aug 2025 led by ICONIQ, per Reuters/BusinessWire" — plausible but NOT
   independently re-verified. Do not cite without checking.
8. RPA maintenance figures (70-75% of TCO is maintenance; 45% of firms see weekly bot breakage) — behind
   analyst paywalls, UNVERIFIED, unusable.
9. ProductRecallRadar's existence and pricing — reported by one worker, not independently re-verified. (Did
   not matter: the free CPSC API killed that idea anyway.)
10. YC's "instant-reject list" from session-1 STATE.md — could NOT be verified. Stop citing it.
11. Bright Data "$300M+ ARR" (Forbes, citing their announcement) and data-extraction market "$5.3B 2024"
    (Market Research Future) — the two budget figures that DID survive sourcing.
12. The session-2 claim that "Anthropic already shipped a Claude Code Usage Report API showing per-user daily spend" and that there was an "80% chance Anthropic closes the per-task gap by Q1 2027" was WRONG on the specifics and the 80% figure was unsourced speculation. Verified 2026-07-26 by fetching code.claude.com/docs/en/analytics directly: the console reports only "Spend this month: per-user total API costs for the current month" and "Spend: daily API costs in dollars alongside user count". There is no per-session, per-task, or cache-hit-rate field. The Enterprise Analytics API at platform.claude.com/docs/en/api/admin/analytics states "The API is not available on the Teams plan." The cross-vendor agent spend idea still died, but on F2, not F7.
13. A session-3 worker reported Red Points pricing as BOTH "$50/user/month self-serve Starter tier" AND "$35,000+/year enterprise only", and admitted redpoints.com/pricing returned HTTP 403 so the cheaper figure was inferred from third-party comparison sites. Both figures are UNVERIFIED until a primary source resolves them.

## Verified facts, safe to rely on

- Deadline text from ycombinator.com/apply: "The deadline to apply on-time is July 27 at 8pm PT; if you apply
  before the deadline, you will get a decision by August 28." Batch Oct-Dec, in person in San Francisco.
- YC founder video: 60 seconds, all cofounders, same physical location. YC's instruction: "Introduce
  yourselves, explain what you're doing and why. No screenshots or postproduction wizardry."
- YC visa handling: "We will connect you with an immigration attorney who will work with you to develop an
  individualized immigration plan."
- YC accepts solo founders but states one-person startups are tough; free cofounder matching offered.
- Paul Graham: "What matters is not ideas, but the people who have them. Good people can fix bad ideas, but
  good ideas can't save bad people."
- Paul Graham on crowded markets: see the F5 correction section above.
- MCP infrastructure is a crowded YC lane: mcp-use (S25), Klavis AI, Manufact, Inconvo.
- Nothing in the docs-for-agents category derives truth from actually calling the API.
- YC's own "Common Misconceptions About Applying to YC" page (ycombinator.com/blog/common-misconceptions-about-applying-to-yc/) states: 57.5% of accepted companies were NOT addressing an RFS; 14.2% were not even incorporated when they applied; 50% were not making money when they applied; 45% had been rejected at least once before.
- The Fall 2026 RFS list has 13 categories: The Primer, The Future of American Defense, A Cloud for Small Software, Multiplayer AI, Compute at Sea, AI-Powered Consumer Products for 1 Billion People, AI for the Aging Population, New Operating Systems for the Physical World, The Best Time to Build in Crypto, Data for the Real World, Proving You're Human, AI-Native Compliance Infrastructure, Self-Maintaining APIs.
- Garry Tan on the recent batches: "Traditional credentials are losing importance while agency and taste are becoming the scarcer inputs." Applicants aged 18-22 up 110%.
- Mark as SINGLE-SOURCE, NOT INDEPENDENTLY VERIFIED: a third-party directory scrape of the Summer 2026 batch listed at least 9 solo-founder companies, and included Context ("structured web data for AI agents") and Coasty ("computer-use API for browser automation"), both in already-crowded lanes.

## Tooling notes for the next session

- `firecrawl` CLI at /opt/homebrew/bin/firecrawl. **Credits: started at 1000, ~700 remaining.**
  `scrape` = 1 credit, `search` = 2 (returns page content, the cheap workhorse), `map` = 1,
  **JSON/extract mode = +4 per page** so structured extraction is expensive. Free plan: 10 scrapes/min,
  concurrency 1-2. Avoid `crawl` and `monitor`.
- **Reddit's .json endpoints 403 consistently this session, even with a User-Agent. Firecrawl cannot scrape
  Reddit either.** Workaround that worked: `firecrawl search "site:reddit.com <query>"`.
- **FREE and unlimited, use heavily:** `curl 'https://hn.algolia.com/api/v1/search?query=X&tags=comment'`,
  `api.github.com/search/issues`, `registry.npmjs.org`, `api.npmjs.org/downloads/point/last-month/PKG`.
- WebSearch budget: ~200 calls/session. Session 2 used roughly 45. It was NOT the bottleneck this time.
- Worker agents used successfully: `glm-worker`, `opencode-worker`, `haiku` via general-purpose. All cheap.
  Every prompt must end with "do not spawn subagents; return what you have" — that fixed session 1's deadlocks.

## Files in this project

- `CLAUDE.md` — orchestration rules. NOTE: its F5 wording is now superseded by the correction above.
- `STATE.md` — this file.
- `ideas.csv` — 39 rows, every idea with kill evidence.
- `REVIVE.md` — **triage of the F5-only kills worth re-testing, with a research plan per candidate.**
- `research/yc-form-actual.md` — the real form, verbatim.
- `research/founder-github.md` — GitHub + npm download analysis.
- `research/refute-agent-action-gate.md` — **THE DECISIVE REFUTATION. READ FIRST.**
- `research/agent-cost-observability.md` — runner-up idea analysis.
- `research/yc-f5-reality-check.md` — the F5 correction evidence.
- `research/crowding-*.md`, `research/f1-*.md`, `research/f5-*.md`, `research/pain-quotes.md`,
  `research/budget-line.md`, `research/round2-5-ideas.md`, `research/round3-5-ideas.md`,
  `research/round4-4-ideas.md`, `research/hedge-5-ideas.md`, `research/verify-kadoa.md`,
  `research/mcp-verification-wedge.md`, `research/tool-firecrawl.md`, `research/tool-tinyfish.md`

## NOT YET WRITTEN (the entire deliverable set)

DECISION.md, APPLICATION.md, VIDEO-SCRIPT.md, PRD.md, BUILD-48H.md, LANDING-COPY.md, OUTREACH.md,
FACTCHECK.md. Scope agreed with the founder: **documents only, no code, no landing page build, no deployment.**
The 48h build plan is a spec the founder executes himself.

## SESSION 3 CORRECTION: the F7 filter was ALSO being applied wrongly

- Session 3 found that F7 was being applied as "a free tool exists, therefore dead". That is the identical fallacy to the already-corrected F5 error, wearing a different hat.
- Fable's checkpoint confirmed it: F7 as applied would have killed Stripe, Firecrawl, Vercel, Linear and Vanta at seed stage, because a free alternative always exists (in-house build, manual labour, a competitor's free tier).
- THE CORRECTED F7: not "does a free tool exist" but "will THIS SPECIFIC WEDGE be commoditized into an adjacent platform's free tier within 12 months, given no moat (network effect, proprietary data, switching cost, brand trust)?" Equivalently: does the free tool solve the target buyer's actual job, or only the data-access sliver of it?
- The proof case: Amazon Project Zero is free to Brand Registry members, and Red Points still charges enterprise prices to real customers. Buyers pay for enforcement workflow and cross-platform coverage, not raw data access.
- Several session-2 kills conflated "the raw data source is free" with "the product is free". That is a category error.
