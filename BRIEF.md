# BRIEF.md — the locked idea and every verified fact behind it

Written 2026-07-26, session 3. **This is the single source of truth for all application documents.**
If a fact is not in this file, it does not go in the application. Every claim here has a primary source
or is explicitly marked UNVERIFIED / DO NOT USE.

---

## THE DECISION

**Committed idea:** consumer-side API breaking-change remediation, narrowed to AI/LLM SDK churn.

**Working name:** MOLT (placeholder, founder may change).

**Pitch sentence:** When an AI provider ships a breaking SDK or API change, we detect it against your actual
codebase and generate the migration, as a local CLI and a GitHub Action that runs in your own CI.

**What it is NOT** (these distinctions are load-bearing, do not blur them):
- NOT SDK generation for API providers. That is Speakeasy / Fern / the late Stainless.
- NOT breaking-change detection or alerting. That is oasdiff / Bump.sh / APIContext / the late Optic.
- NOT dependency version bumping. That is Dependabot / Renovate.
- NOT framework or language migration. That is OpenRewrite / Moderne.
- It is the JOIN of detection and remediation, aimed at the API CONSUMER's calling code.

**Why the narrowing to AI/LLM providers:** highest churn rate, forced deprecations, every AI startup is
exposed, and it is where the founder has genuine standing (codex-spend already reverse-engineers OpenAI's
undocumented local formats). Fable's judgment: the narrowing fixes the founder-market-fit narrative, it does
NOT fix F2. Be honest about that.

**Architecture that clears F3 (no trust wall):**
- Tier 1, local CLI: code never leaves the developer's machine. Zero credentials, zero OAuth, zero install
  against an org. This is the first-ten-users product.
- Tier 2, GitHub Action: runs inside the CUSTOMER's own CI on their own `GITHUB_TOKEN`, which is scoped to a
  single workflow run, auto-expiring, declared in their own YAML, revocable by deleting one file. The founder
  never holds a standing credential.
- **DO NOT propose a GitHub App with a "PR-only" scope. It does not exist.** Opening a PR requires
  `contents: write` plus `pull_requests: write`, and `contents: write` reads to any security reviewer as full
  push access. Claiming otherwise signals not understanding GitHub's permission model.

**The honest weakness, to be stated in the application rather than hidden:** F2. No company today pays a named
vendor for this. The current "budget line" is invisible engineering hours. Fable's framing: *"the budget line
is currently invisible engineering hours, we're making it a line item."* Fable's requirement: get one real
pilot user or paying customer before submitting, or the application dies on "who pays for this and why now."

---

## F1 — PAIN EVIDENCE. All verified, all with working URLs.

**The headline quote.** HN, 2026-04-20, user egorfine, on Stripe shipping stripe-node v21 and v22 (two
breaking major versions) within roughly one week:
> "Releasing two MAJOR SDK versions with breaking changes in a single week doesn't help either. I dread every
> time they release a new SDK version because for me it means only more work for zero value. I've got so
> incredibly tired of their constant flow of 'innovation' in the API and SDK that I have finally gave up and
> created another SDK for Stripe from scratch."
https://news.ycombinator.com/item?id=47830575

Corroborating primary source for the release cadence: stripe-node v21.0.0 released 2026-03-26, pinning API
version `2026-03-25.dahlia`, described as containing breaking changes with a migration guide; v22.0.0 followed
2026-04-03. https://github.com/stripe/stripe-node/releases/tag/v21.0.0

**Cloudflare.** HN, 2025-07-16, user freedomben:
> "When they make a change that breaks the existing API contract it always makes for several miserable days
> for me."
https://news.ycombinator.com/item?id=44578490

**PostHog, silent breakage with no migration path.** GitHub issue #65834, 2026-06-24, user
aayushpagare21-compcoder:
> "The Batch Export API appears to have introduced a breaking change to the `destination.type` enum. Our
> integration used `S3` as the destination type and had been working successfully. Without any changes on our
> side, requests started failing with the following error: invalid_input: The 'S3' destination type is
> deprecated and can no longer be created."
https://github.com/PostHog/posthog/issues/65834

**The cultural cost.** HN, 2025-03-20, user divan:
> "The worst thing is that it's a cultural aspect. This deprecation and breaking stuff hell is a result of
> millions of micro-choices. Thousands of person-hours are spent daily."
https://news.ycombinator.com/item?id=43422162

**OpenAI model deprecation.** HN, 2024-02-22, user blagie:
> "OpenAI just announced they're killing GPT-3 and other older models... If you have other models baked into
> your codebase, you're looking at a massive migration. Find any public information from OpenAI about this.
> See how long it takes you."
https://news.ycombinator.com/item?id=39456140

**OpenAI shutting off older models.** HN, 2024-01-04, user superkuh:
> "The biggest openai news today is them turning off API access to their old top of the line models like
> text-davinci-003 (gpt3.5) and many others (ada, babbage, curie) on Jan 4th (today)."
https://news.ycombinator.com/item?id=38871130

**No migration guide provided, library case 1.** GitHub jax-fem issue #88, 2026-05-14, user pavelkomarov:
> "We were building a 3D wing shape-optimisation pipeline and ran into API changes with no migration guide.
> The Mesh constructor changed from accepting a meshio.Mesh object to requiring raw numpy arrays.
> source_info was removed from Problem with no documented replacement... it's unclear how to bridge the gap."
https://github.com/deepmodeling/jax-fem/issues/88

**No migration guide provided, library case 2.** GitHub RootEncoder issue #2118, 2026-06-27, user
MikalaiKryvusha:
> "RootEncoder 2.x introduced significant breaking changes to the public API compared to 1.x. These changes
> are not reflected in the README or a migration guide, which makes upgrading unnecessarily painful."
https://github.com/pedroSG94/RootEncoder/issues/2118

**Backward-compatibility promise broken.** GitHub patchloom issue #758, 2026-06-22, user SebTardif:
> "This is a source-breaking change for anyone who was using the high-level library API directly... We did
> not provide overloaded / deprecated shims or migration guidance."
https://github.com/patchloom/patchloom/issues/758

**Forced mass migration, framed as a company's reason to exist.** HN Who Is Hiring, 2026-02-05:
> "If you've ever been mass-migrated off a deprecated API endpoint or debugged why your subgraph stopped
> syncing, you understand the problem we're solving."
https://news.ycombinator.com/item?id=46857488

**Unversioned API, no deprecation policy.** GitHub StellarGate issue #121, 2026-07-16, user Darkdruce:
> "Routes are unversioned (/payments, /merchants), so any breaking change affects all clients at once...
> without versioning there's no way to evolve request/response shapes without breaking integrators."
https://github.com/StellarGateLabs/StellarGate/issues/121

### DO NOT USE — F1 claims that failed verification
- **Postman State of the API 2025, "69% of developers now spend more than 10 hours a week on API related
  work."** COULD NOT BE VERIFIED. The page is JavaScript-rendered and the statistic is not in the static HTML.
  **Do not put this number in the application.**
- "Unmanaged API changes cause 40% of integration failures and cost teams 15-20 hours per incident."
  Sourced only to a vendor blog (theneo.io). **Directional only, do not cite as fact.**
- No vendor-published forced deprecation schedule (Meta Graph API, Google Maps, Stripe) was retrieved from a
  primary source. If the application wants to claim "forced, recurring, scheduled breakage", someone must
  fetch the actual policy page first.

---

## F5 — COMPETITIVE LANDSCAPE. Verified 2026-07-26 against live product pages.

The category splits cleanly in two, and nobody bridges it.

**Group 1, DETECTION ONLY. They tell you something broke. They do not fix your code.**
| Company | Their own words | Source |
|---|---|---|
| oasdiff | "Turns every API change into a review on your pull request." Detects 506 types of API modification. OSS Apache 2.0 plus a paid Pro tier. | oasdiff.com |
| Bump.sh | "Every change is diffed before it ships. Breaking changes flagged, changelog written, users notified." | bump.sh |
| APIContext | "Catch schema drift before your customers do." Synthetic monitoring, JSON schema validation. | apicontext.com |
| TestSprite | AI testing platform, detects API regression via behavioural observation. | testsprite.com |
| Optic | Sold "OpenAPI linting, diffing and testing" with breaking-change detection. **Acquired by Atlassian, repo archived 2026-01-12.** | github.com/opticdev/optic |

**Group 2, CODE REMEDIATION, but not for third-party APIs.**
| Company | Their own words | Source |
|---|---|---|
| OpenRewrite | OSS framework, 10,000+ recipes. Has a `rewrite-third-party` module but the emphasis is framework and language upgrades (Java 8 to 17, Spring Boot). | github.com/openrewrite/rewrite-third-party |
| Moderne | Code transformation on "Lossless Semantic Trees", 10,000+ remediation recipes across 40+ domains. Third-party API coverage not specified. | moderne.ai |
| Codemod.com | "Code Intelligence & Automation Platform for the AI Era." 2M+ codemod runs. No third-party API recipes marketed. | codemod.com |
| Grit.io | GritQL, "a declarative query language for searching and modifying source code", 200+ standard patterns. | docs.grit.io |

**Group 3, PROVIDER-SIDE SDK GENERATION. Serves the provider, not the consumer.**
- **Stainless.** Its own copy: "Whenever your API spec changes, Stainless automatically regenerates your SDKs
  and opens a pull request in your repo, so your clients stay in sync." That is the PROVIDER's own repo.
  **CONFIRMED: acquired by Anthropic, announced 2026-05-18; would "wind down all hosted Stainless products,
  including its SDK."** https://techcrunch.com/2026/05/18/anthropic-has-acquired-the-dev-tools-startup-used-by-openai-google-and-cloudflare/
- **Speakeasy.** Current homepage headline verbatim: **"AI needs to connect. You need to control."** Positions
  as the enterprise control plane for AI, managing MCPs, Skills and Assistants. No public pricing.
  (An earlier draft misquoted this headline. Use the verified wording.) speakeasy.com
- **Fern.** Still operating. "Upgrade your developer and agent experience", docs, SDKs and CLI "from one
  source of truth." Free tier; enterprise pricing not public. buildwithfern.com

**Group 4, DEPENDENCY TOOLS. Version bumps, not semantic fixes.**
- **Renovate**, own docs: "Major updates often have breaking changes which require manual changes in your code
  before they can be merged." docs.renovatebot.com
- **Dependabot**: version bumps in manifests.
- **GitHub Copilot Autofix**: scoped to code-scanning alerts, not API changes.
- Depot, Socket.dev, Endor Labs: dependency security and versioning, not consumer-code remediation.

**The F5 conclusion, stated as the differentiation thesis:** codemods for breaking changes exist today only
where the library AUTHOR ships them (Next.js, Material UI, Zod). No vendor maintains a corpus of historical
third-party breaking changes plus consumer-side migrations. Detection companies get acquired (Optic to
Atlassian) or stay tooling (oasdiff). Provider-side SDK companies get acquired (Stainless to Anthropic) or
pivot away (Speakeasy). Nobody is serving the consumer.

---

## F7 — THE HONEST COMPOUNDING STORY

**Do not overclaim a moat.** Verified assessment: the corpus is a MAINTENANCE-effort moat, not a network
effect and not genuinely-hard-to-collect data. A funded competitor, or Postman (which owns Akita and the API
Network), could redo the top 20 providers in weeks.

Arguments that DO hold and may be used:
- GitHub/Copilot cannot trivially ship this because it requires knowing each provider's change SEMANTICS,
  which GitHub does not inherently possess.
- Anthropic just absorbed Stainless and is winding down its hosted SDK products, which vacates rather than
  occupies this lane.
- Freshness and completeness across many providers is genuinely tedious, and the founder's demonstrated
  edge is precisely industrial-scale scraping and parsing of inconsistent formats.

Argument that must NOT be made: that this is defensible proprietary data with a network effect. It is not,
and a partner will see through it.

---

## FOUNDER FACTS. Verified from the CV PDF, GitHub and npm. Safe to cite.

- Rishet Mehra. Solo. Indian citizen in India. Not a US person. [redacted-email], [redacted-phone].
- B.Tech Mathematics and Computing, Delhi Technological University, 2023-2027. Currently a student.
- GitHub github.com/rishet11: 49 public repos, ~2.5 years old, active daily, no exposed secrets.
- **codex-spend**, npm v1.3.1, **645 downloads last month.** CLI parsing OpenAI Codex's local SQLite databases
  and streamed JSONL logs to report token burn and cost, factoring prompt-caching discounts, handling multiple
  undocumented Codex storage-format variations. **Built because his own agent bills shocked him and nothing
  told him where the money went. This is the origin story for the committed idea.**
- **omx-cmd**, npm v1.0.4, **262 downloads last month.**
- **spaceatc**: multi-agent LangGraph system, SGP4 orbital mechanics, YOLO26 vision, human-in-the-loop
  approval checkpoints, SQLite state, deterministic safety validation. Live demo on Hugging Face.
- **VidWise AI**: retrieval over YouTube transcripts, FAISS, context compression, MultiQuery, eval metrics to
  DuckDB, retrieval-drift tracking, RAGAS. Includes an MCP server. Live demo on Hugging Face.
- **LeadPilot**: multi-source scraping (Google Maps, company sites, Instagram) via Apify plus BeautifulSoup
  with Gemini filtering, 5,000+ heterogeneous records normalized, deduplicated, enriched, cron automation.
- **graphify**: a Claude Code skill building knowledge graphs from code, PDFs and images.
- **Zanista AI (UK), AI R&D Intern, Jul-Sep 2025.** Scrapy/Playwright/Selenium scrapers against JS-rendered
  pages behind paywalls and login/auth, rate limits, retries, HTTP status-code edge cases, **10,000+
  articles/day**. Regex and custom parsers over messy HTML and inconsistent JSON, dedup and normalization into
  PostgreSQL; schema validation plus retry logic "cut manual cleanup to near zero". LLM pipelines
  (summarization, NER, sentiment, topic clustering) over the cleaned corpus.
- **BharatFare Travel & Technologies (UK), UI/UX and Web Dev Intern, Nov 2025-Jan 2026.** Triaged a 281-issue
  backlog, shipped 40+ fixes.
- **Rank 27 of 16,000+ in Google PromptWars** (national Google AI competition).
- **5x national hackathon winner. 2 published npm packages.**
- **Co-Head of E-Cell DTU, 500+ members, organized E-Summit '25, 40,000+ footfall.** Real distribution asset.

**DO NOT CLAIM:** graphify's "71.5x token reduction" (self-reported, unverified). Orbital-mechanics accuracy
in spaceatc (code exists, physics not validated).

**Honest answers required on the form:** people using your product = No for the pitched product (codex-spend's
645 monthly downloads are a separate, true fact and may be cited as such). Revenue = No. Legal entity = No.
Investment = No. Fundraising = No.

---

## YC FACTS. Verified.

- **Deadline: July 27 2026, 8:00 PM PT = July 28 08:30 IST.** From ycombinator.com/apply: "The deadline to
  apply on-time is July 27 at 8pm PT; if you apply before the deadline, you will get a decision by August 28."
- Batch runs October to December 2026, in person in San Francisco.
- **Batch choice: Fall 2026. FOUNDER DECIDED THIS EXPLICITLY. Do not re-litigate.** The form's radio currently
  sits on "A batch after Fall 2026" and MUST be flipped to Fall 2026 before submitting.
- Founder video: 60 seconds. YC's instruction: "Introduce yourselves, explain what you're doing and why. No
  screenshots or postproduction wizardry."
- Visa: "We will connect you with an immigration attorney who will work with you to develop an individualized
  immigration plan."
- YC accepts solo founders but states one-person startups are tough.
- **From YC's "Common Misconceptions About Applying to YC":** 57.5% of accepted companies were NOT addressing
  an RFS; 14.2% were not incorporated when they applied; 50% were not making money; 45% had been rejected at
  least once before. https://www.ycombinator.com/blog/common-misconceptions-about-applying-to-yc/
- **Garry Tan on recent batches:** "Traditional credentials are losing importance while agency and taste are
  becoming the scarcer inputs." Applicants aged 18-22 up 110%.
- **Fall 2026 RFS, 13 categories.** The relevant one is **"Self-Maintaining APIs: Enable API providers to
  automatically update customer codebases when breaking changes or features launch."** Note the RFS names the
  PROVIDER as the buyer; the committed strategy sells to the CONSUMER instead. Be prepared to explain that
  choice rather than pretend not to notice it.
- Paul Graham: "A crowded market is actually a good sign, because it means both that there's demand and that
  none of the existing solutions are good enough." And: "You don't need to worry about entering a 'crowded
  market' so long as you have a thesis about what everyone else in it is overlooking."
- SINGLE-SOURCE, NOT INDEPENDENTLY VERIFIED: a third-party scrape of the Summer 2026 batch listed at least 9
  solo-founder companies and included "Context: structured web data for AI agents" and "Coasty: computer-use
  API for browser automation". Useful as background, **do not cite in the application.**

---

## THE FORM. Every question, verbatim. Source: research/yc-form-actual.md.

Only ONE hard character limit exists: the 50-character company description.

**Founders**
- Who writes code, or does other technical work on your product? Was any of it done by a non-founder? Please explain.
- Are you looking for a cofounder?

**Founder Video** — required, 1 minute, max 100 MB.

**Company**
- Company name (required)
- Describe what your company does in 50 characters or less. (required) **50 CHAR HARD LIMIT**
- Company URL, if any
- If you have a demo, attach it below. (max 3 minutes / 100 MB)
- Please provide a link to the product, if any.
- If login credentials are required for the link above, enter them here.
- What is your company going to make? Please describe your product and what it does or will do.
- Where do you live now, and where would the company be based after YC? (format: City A, Country A / City B, Country B)
- Explain your decision regarding location.

**Progress**
- How far along are you?
- How long have each of you been working on this? How much of that has been full-time? Please explain.
- What tech stack are you using, or planning to use, to build this product? Include AI models and AI coding tools you use.
- Are people using your product? (Yes/No)
- Do you have revenue? (Yes/No)
- If you are applying with the same idea as a previous batch, did anything change? If you applied with a different idea, why did you pivot and what did you learn from the last idea?
- If you have already participated or committed to participate in an incubator, "accelerator" or "pre-accelerator" program, please tell us about it.

**Idea**
- Why did you pick this idea to work on? Do you have domain expertise in this area? How do you know people need what you're making?
- Who are your competitors? What do you understand about your business that they don't?
- How do or will you make money? How much could you make?
- If you had any other ideas you considered applying with, please list them. One may be something we've been waiting for. Often when we fund people it's to do something they list here and not in the main application.

**Equity**
- Have you formed ANY legal entity yet? (Yes/No)
- Have you taken any investment yet? (Yes/No)
- Are you currently fundraising? (Yes/No)

**Curious**
- What convinced you to apply to Y Combinator? Did someone encourage you to apply? Have you been to any YC events?
- How did you hear about Y Combinator?

**Batch Preference**
- What batch do you want to apply for? (Fall 2026 / A batch after Fall 2026) — **MUST be Fall 2026**

**STILL MISSING: the separate founder-profile form** ("Complete my profile"). Not captured. The founder has
been asked for it twice. It normally holds the background questions (most impressive thing built, a time you
hacked a non-computer system, education, employment).

---

## STYLE RULES FOR ALL DOCUMENTS

- Terse, evidence-first, verdict in sentence one.
- **No em-dashes.** Use commas, periods or parentheses.
- No AI tells: delve, leverage, seamless, robust, "it's worth noting", "not just X but Y".
- Vary sentence length. Specific over generic.
- State what is unverified rather than smoothing over it.
- Never put an agent-sourced funding figure, ARR number or customer count in the application.
- Every claim must survive: could a YC partner falsify this with one Google search?
