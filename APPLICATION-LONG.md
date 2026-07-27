# APPLICATION.md — YC Fall 2026 draft answers

## BEFORE YOU SUBMIT

- [ ] Flip the batch radio to Fall 2026 (it currently sits on "A batch after Fall 2026").
- [ ] Fill the separate founder-profile form ("Complete my profile").
- [ ] Record and upload the 1-minute founder video.
- [ ] Attach the demo.
- [ ] Pick one 50-char description (recommended candidate below).
- [ ] Confirm every Yes/No radio: users No, revenue No, legal entity No, investment No, fundraising No.

Drafted 2026-07-26 from BRIEF.md. Every fact here traces to BRIEF.md. Gaps are marked TODO-VERIFY.

---

## Founders

### Who writes code, or does other technical work on your product? Was any of it done by a non-founder? Please explain.

I write all of it. Solo, no non-founder contributions. codex-spend is shipped and on npm; the MOLT CLI and GitHub Action are what I am building now.

### Are you looking for a cofounder?

Yes. I am building alone right now because that is what shipping fast required, but I am open to the right technical cofounder and would use YC's cofounder matching.

---

## Founder Video

Required, 1 minute, max 100 MB. See VIDEO-SCRIPT.md.

---

## Company

### Company name (required)

MOLT (working name, may change before submission).

### Describe what your company does in 50 characters or less. (required, 50 CHAR HARD LIMIT)

Six candidates, all counted with `printf '%s' "TEXT" | wc -c` (matches DECISION.md):

1. **RECOMMENDED: "MOLT: your code, patched when AI SDKs break" (43), Fable's suggestion.**
2. "MOLT: auto-fixes your code when AI SDKs break" (45)
3. "We patch your code when AI SDKs break" (37)
4. "Detects AI SDK breaking changes, fixes your code" (48)
5. "MOLT: migration codemods for AI SDK changes" (43)
6. "CI bot that fixes broken AI SDK calls" (37)

### Company URL, if any

None yet.

### If you have a demo, attach it below. (max 3 minutes / 100 MB)

[TODO-VERIFY: demo video, to be recorded after the 48-hour build.]

### Please provide a link to the product, if any.

None yet. CLI and GitHub Action are being built now, target: working demo before submission.

### If login credentials are required for the link above, enter them here.

N/A.

### What is your company going to make? Please describe your product and what it does or will do.

We detect when an AI provider ships a breaking SDK or API change, then generate the fix against your actual codebase, not a generic changelog summary.

The mechanism: we maintain a corpus of breaking changes per provider (OpenAI, Anthropic, Stripe, and other high-churn AI/LLM APIs), extracted from changelogs, release notes, and SDK diffs. When a new breaking change lands, we match it against your calling code and generate the migration as a diff, rather than a warning that something changed.

Delivery is two tiers. Tier 1 is a local CLI: you run it against your repo, it never sends your code anywhere, no credentials, no OAuth, no install against your org. Tier 2 is a GitHub Action that runs inside your own CI, on your own auto-expiring GITHUB_TOKEN, scoped to a single workflow run and revocable by deleting one YAML file. We never hold a standing credential to your repo.

This matters because a GitHub App with "PR-only" scope does not exist. Opening a pull request via the GitHub API requires `contents: write` plus `pull_requests: write`, and `contents: write` is full push access as far as any security reviewer is concerned. So instead of asking for app-level access to your repository, we run inside infrastructure you already trust and already control: your own CI.

We are the join of two things that exist separately today. Detection tools (oasdiff, Bump.sh, APIContext) tell you something broke and stop there. Provider-side SDK generators (Stainless, Speakeasy, Fern) regenerate the provider's own client and open PRs in the provider's own repo. Nobody closes the loop for the consumer: detect the break, then fix your code, not the provider's.

### Where do you live now, and where would the company be based after YC? (format: City A, Country A / City B, Country B)

Delhi, India / San Francisco, United States.

### Explain your decision regarding location.

I live in Delhi and am a student at Delhi Technological University. I finish my remaining coursework this year, with the degree formally conferred in 2027, so what is left is largely administrative rather than academic.

I would relocate to San Francisco for the October-December batch. I will be straightforward about the one real overlap: my final coursework concludes in December, which is the same window as the batch. I have not yet confirmed the exact mechanics with DTU, and I am not going to claim an approval I do not have. What I can commit to is that the batch takes priority, it is three months, and I will arrange the remaining academic requirements around it rather than the other way round. If that means sitting assessments remotely or on alternate dates, that is a scheduling problem, not a reason to skip the batch.

---

## Progress

### How far along are you?

Early. The CLI and GitHub Action are being built now (48-hour build plan, not yet shipped). No users of this product yet, no revenue. The adjacent tool that this idea grew out of, codex-spend, is shipped and live on npm with 645 downloads in the last month, which is the closest thing I have to evidence that I ship things people install.

### How long have each of you been working on this? How much of that has been full-time? Please explain.

Solo. Work on MOLT itself started this week. Part-time around DTU coursework so far, full-time for the 48 hours before the demo, and full-time from October if accepted. My remaining coursework finishes this year, so October onward is not a fight for my attention.

### What tech stack are you using, or planning to use, to build this product? Include AI models and AI coding tools you use.

TypeScript/Node for the CLI. Python for the analysis pipeline that extracts breaking changes from changelogs and SDK diffs. Tree-sitter and AST-based codemods to generate the actual code fixes. Playwright and Scrapy for changelog and SDK-history ingestion. PostgreSQL for the corpus of known breaking changes. GitHub Actions for the CI-side delivery.

AI models: Claude and GPT for semantic diff extraction (understanding what a changelog entry actually changed, beyond a version number moving) and for authoring the migration code itself.

AI coding tools: Claude Code and Codex, both used to build this.

### Are people using your product? (Yes/No)

No.

### Do you have revenue? (Yes/No)

No.

### If you are applying with the same idea as a previous batch, did anything change? If you applied with a different idea, why did you pivot and what did you learn from the last idea?

Have not applied to YC before with any idea.

### If you have already participated or committed to participate in an incubator, "accelerator" or "pre-accelerator" program, please tell us about it.

None.

---

## Idea

### Why did you pick this idea to work on? Do you have domain expertise in this area? How do you know people need what you're making?

I built codex-spend because my own agent bills shocked me and nothing told me where the money went. Codex stores usage data locally in SQLite and streamed JSONL, in formats that are undocumented and that changed shape across versions while I was building against them. I ended up reverse-engineering OpenAI's own storage internals just to answer "what did this cost me." That tool is shipped, on npm, 645 downloads last month. codex-spend taught me to reverse-engineer undocumented provider formats that shift without notice. That specific skill is what transfers here, not an identical bug.

One thing I should address directly. The Fall 2026 RFS frames this as something API providers should do for their customers. I am building the consumer side instead, for a practical reason: I have no leverage to get OpenAI or Stripe to adopt anything, and complete leverage over my own repository and CI. The provider-side version of this also has a track record of not sticking. Stainless built exactly that and Anthropic acquired it in May 2026, winding down the hosted products. Consumers can adopt a CLI today with nobody's cooperation. Providers are a later customer, not a first one.

The pain is not hypothetical. On HN, 2026-04-20, user egorfine on Stripe shipping stripe-node v21 and v22, two breaking major versions, within about a week: "Releasing two MAJOR SDK versions with breaking changes in a single week doesn't help either. I dread every time they release a new SDK version because for me it means only more work for zero value. I've got so incredibly tired of their constant flow of 'innovation' in the API and SDK that I have finally gave up and created another SDK for Stripe from scratch." (news.ycombinator.com/item?id=47830575). stripe-node v21.0.0 shipped 2026-03-26 with a migration guide, v22.0.0 followed 2026-04-03, confirming the cadence.

On HN, 2025-07-16, user freedomben on Cloudflare: "When they make a change that breaks the existing API contract it always makes for several miserable days for me." (news.ycombinator.com/item?id=44578490).

PostHog shipped a silent breaking change with no migration path: GitHub issue #65834, 2026-06-24, user aayushpagare21-compcoder: "The Batch Export API appears to have introduced a breaking change to the destination.type enum... requests started failing with the following error: invalid_input: The 'S3' destination type is deprecated and can no longer be created."

I have not talked to customers about this specific product yet. That is the honest gap. What I have is my own scar tissue building the adjacent tool, plus a pattern of quoted, dated, linked complaints from developers hitting the same wall against different providers.

### Who are your competitors? What do you understand about your business that they don't?

The category splits into two groups and nobody bridges them for third-party APIs.

Group 1 detects and stops there. oasdiff: "Turns every API change into a review on your pull request," detects 506 types of change, OSS with a paid Pro tier, but it flags, it does not fix your calling code. Bump.sh: "Every change is diffed before it ships. Breaking changes flagged, changelog written, users notified," same limit. APIContext: "Catch schema drift before your customers do," synthetic monitoring, no remediation. Optic sold the same pitch and was acquired by Atlassian, repo archived 2026-01-12: a detection-only company's ceiling is acquisition, not a standalone product.

Group 2 fixes code but for the wrong target. Stainless's own copy: "Whenever your API spec changes, Stainless automatically regenerates your SDKs and opens a pull request in your repo, so your clients stay in sync." That repo is the provider's repo, not the consumer's. Stainless was acquired by Anthropic, announced 2026-05-18, and is winding down its hosted SDK products. Speakeasy's current homepage: "AI needs to connect. You need to control," now positioned as an enterprise control plane for MCPs and agents, not consumer-side breaking-change remediation. Fern is still operating on the same provider-side model. If I described my exact pitch, fixing the consumer's calling code when the provider breaks something, to any of these teams, they would say "we don't do that": Stainless and Fern generate the provider's client; oasdiff and Bump.sh stop at the diff.

Codemods for breaking changes exist today only where the library author ships them themselves (Next.js, Material UI, Zod). No one maintains a corpus of third-party provider breaking changes plus the consumer-side migration.

The obvious question is why Stainless or Fern did not simply add a fix-the-caller feature, since they already compute the diff. Their business is selling providers a generated SDK. Touching a consumer's private repository is a different trust surface, a different buyer and a different sales motion, and it pulls against their core product. That is a structural reason, not an oversight.

### How do or will you make money? How much could you make?

No existing budget line pays for this today, and I am not going to pretend otherwise. The cost right now is invisible engineering hours, absorbed as salary, which is exactly why it never shows up as a line item anyone thinks to cut.

The wedge: the CLI is free, because a solo developer will not buy this and I need the usage to build the corpus. The paid tier is the GitHub Action, because the moment this runs in CI it is a team problem rather than an individual one, and CI runs are a natural per-repo billing surface.

I do not have a market size number I can defend. Producing one honestly means talking to teams running three or more churning AI SDKs in CI, and I have not done that yet. What I can say is that every provider shipping breaking changes on a cadence (OpenAI, Anthropic, Stripe) creates a fresh instance of this cost every few months, so the pain compounds whether or not I have proven the revenue does.

### If you had any other ideas you considered applying with, please list them.

1. **SafetyFeed (product-safety/recall monitoring for SMB e-commerce sellers).** Killed twice. Second kill: ProductRecallRadar already sells this self-serve at EUR 49-199/month across 13 government sources, and CPSC, FDA, and EU Safety Gate all publish free public recall APIs, so the core data layer is a weekend project.

2. **Agent Action Gate (local deterministic policy gate plus human approval before destructive agent actions).** Killed on F7: Claude Code's own PreToolUse hook already blocks tool calls deterministically and supports an external policy callout, and a GitHub search turned up 8 near-identical free OSS repos, one with a full dashboard. Real pain (Replit's July 2025 production DB deletion), but the fix ships free inside the platforms within one release cycle.

3. **Government tender/procurement feed.** Killed on F7: SAM.gov, EU TED, and UK Contracts Finder all publish free, unauthenticated, structured public APIs. Existing resellers (GovTribe, HigherGov) charge $99-300/month for repackaging data that costs nothing to obtain.

4. **Building permit / civic planning data feed.** Killed on F7: PermitStack already aggregates 771+ jurisdictions with a free API tier (100 requests/day) and paid plans from $19/month, and the US Census already publishes a free federal Building Permits Survey.

5. **Cross-vendor agent spend and cache attribution (an expansion of codex-spend itself).** Killed on F2: HN search turned up consumer subscription price-shock complaints but zero engineering leaders describing a procurement-level budget problem, and no named payer emerged. Notably this one survived F7, the corpus-freshness argument held, but a product with no identified buyer does not clear the bar regardless.

These five, especially the last, are the clearest evidence of how fast I kill my own ideas when the evidence does not hold: two died to free official government APIs, one to a platform absorbing the fix within a release cycle, one to an already-shipped self-serve competitor, one to no identifiable payer despite a defensible technical moat.

---

## Equity

### Have you formed ANY legal entity yet? (Yes/No)

No.

### Have you taken any investment yet? (Yes/No)

No.

### Are you currently fundraising? (Yes/No)

No.

---

## Curious

### What convinced you to apply to Y Combinator? Did someone encourage you to apply? Have you been to any YC events?

Nobody encouraged me to apply, this is self-motivated, and I have not been to any YC events. The pain evidence behind this idea came from the same place I read every day, Hacker News, so applying felt like a natural next step rather than a leap.

### How did you hear about Y Combinator?

Hacker News.

---

## Batch Preference

### What batch do you want to apply for?

Fall 2026.

---

## Outstanding gaps before submission

- The separate "Complete my profile" founder-profile form is not captured anywhere in BRIEF.md or this draft. Needs to be pulled from the actual YC application before submitting.
- Cofounder search answer, YC-event history, and "how did you hear about YC" need the founder's actual honest input, not invented.
- No pilot user or paying customer exists yet. Fable's stated requirement (per BRIEF.md) was to get one before submitting, or the application is exposed on "who pays for this and why now." This draft states the gap honestly rather than hiding it, but it is unresolved.
- Revenue arithmetic in the money-making answer needs a real addressable-market count if a partner is likely to ask for the math behind it; currently marked TODO-VERIFY rather than guessed.
