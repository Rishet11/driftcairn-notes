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

We maintain a corpus of breaking changes per provider (OpenAI, Anthropic, Stripe, and other high-churn AI/LLM APIs), extracted from changelogs and SDK diffs. When a break lands, we match it against your calling code and generate the migration as a diff, not a warning.

Two delivery modes. A local CLI: run it against your repo, code never leaves your machine, no credentials. A GitHub Action: runs inside your own CI, on your own auto-expiring GITHUB_TOKEN, scoped to a single workflow run, revocable by deleting one YAML file (a "PR-only" GitHub App scope doesn't exist; opening a PR requires push-level access).

We're the join of two things that exist separately: detection tools (oasdiff, Bump.sh) that flag and stop, and provider-side SDK generators (Stainless, Fern) that fix the provider's own client, not yours. Nobody closes the loop for the consumer.

The corpus today covers one provider.

### Where do you live now, and where would the company be based after YC? (format: City A, Country A / City B, Country B)

Delhi, India / San Francisco, United States.

### Explain your decision regarding location.

I live in Delhi and study at Delhi Technological University. Remaining coursework finishes this year (degree conferred 2027), mostly administrative from here.

I'd relocate to San Francisco for the October-December batch. The one real overlap: my final coursework concludes in December, the same window. I haven't confirmed the exact mechanics with DTU, and I won't claim an approval I don't have. What I can commit to: the batch takes priority, it's three months, and I'll arrange remaining academic requirements around it, including remote or alternate-date assessments if needed. That's a scheduling problem, not a reason to skip the batch.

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

I built codex-spend because my own agent bills shocked me and nothing told me where the money went. Codex stores usage data in SQLite and JSONL, in undocumented formats that shifted across versions while I built against them. codex-spend taught me to reverse-engineer undocumented provider formats that shift without notice. That skill transfers here, not an identical bug. It's shipped, on npm, 645 downloads last month.

The Fall 2026 RFS frames this as a provider-side product. I build the consumer side, for a practical reason: I cannot make OpenAI or Stripe adopt anything, and I can change my own repo and CI today. The provider-side version also has a record of not sticking. Stainless built exactly that, and Anthropic acquired it in May 2026, winding down its hosted SDKs. A consumer can install a CLI with nobody's cooperation.

The pain isn't hypothetical. HN, 2026-04-20, egorfine, on Stripe shipping two breaking SDK versions in a week: "I dread every time they release a new SDK version because for me it means only more work for zero value... I've finally gave up and created another SDK for Stripe from scratch." (news.ycombinator.com/item?id=47830575). On Cloudflare, HN, 2025-07-16, freedomben: a breaking contract change means "several miserable days."

I haven't talked to customers about this specific product yet. That's the honest gap: scar tissue from the adjacent tool, plus dated complaints against different providers.

### Who are your competitors? What do you understand about your business that they don't?

The category splits into two groups, and nobody bridges them for third-party APIs.

Group 1 detects and stops there. oasdiff flags 506 types of API change on your PR. Bump.sh diffs changes before they ship. None fix your calling code. Optic sold the same pitch and was acquired by Atlassian, repo archived 2026-01-12: detection's ceiling is acquisition, not a product.

Group 2 fixes code for the wrong target. OpenRewrite and Moderne remediate mostly framework upgrades. Stainless auto-regenerates the provider's own SDK and opens PRs in the provider's repo, not the consumer's; Anthropic acquired it, announced 2026-05-18, winding down its hosted SDKs. Speakeasy and Fern do the same provider-side generation. Describe my pitch, fix the consumer's code when a provider breaks something, to any of them and they'd say "we don't do that": Stainless and Fern generate the provider's client; oasdiff and Bump.sh stop at the diff.

Codemods for breaking changes exist today only where the library author ships them (Next.js, Material UI, Zod). Nobody maintains a corpus of third-party breaks plus consumer-side migrations. Renovate and Dependabot just bump versions.

Why didn't Stainless or Fern add a fix-the-caller feature? Their business is selling providers a generated SDK. A consumer's private repo is a different trust surface, working against their core product.

### How do or will you make money? How much could you make?

No existing budget line pays for this today. The cost right now is invisible engineering hours, absorbed as salary, which is why it never shows up as a line item anyone thinks to cut.

The wedge: the CLI is free, because a solo developer won't buy this and I need the usage to build the corpus. The paid tier is the GitHub Action, because the moment this runs in CI it's a team problem, and CI runs are a natural per-repo billing surface.

I don't have a market size number I can defend. Producing one honestly means talking to teams running multiple churning AI SDKs in CI, and I haven't done that yet. What I can say: every provider shipping breaking changes on a cadence (OpenAI, Anthropic, Stripe) creates a fresh instance of this cost every few months.

### If you had any other ideas you considered applying with, please list them.

1. SafetyFeed (recall monitoring for SMB e-commerce sellers). Killed: ProductRecallRadar already sells this at EUR 49-199/month, and CPSC, FDA, and EU Safety Gate publish free public recall APIs.

2. Agent Action Gate (deterministic policy gate plus human approval before destructive agent actions). Killed: Claude Code's own PreToolUse hook already blocks tool calls deterministically, and 8 near-identical free OSS repos exist, one with a full dashboard.

3. Government tender/procurement feed. Killed: SAM.gov, EU TED, and UK Contracts Finder publish free unauthenticated APIs; resellers charge $99-300/month for repackaging data that costs nothing to obtain.

4. Building permit/civic planning data feed. Killed: PermitStack already aggregates 771+ jurisdictions with a free API tier, and the US Census publishes a free federal Building Permits Survey.

5. Cross-vendor agent spend and cache attribution (expansion of codex-spend). Killed: zero engineering leaders describing a procurement-level budget problem, no named payer, despite the corpus-freshness thesis holding.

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

- **The separate "Complete my profile" founder-profile form is still not captured.** Pull it from the live YC application. This is the largest remaining gap.
- **No pilot user exists yet.** Fable's requirement was one real user before submitting, or the application is exposed on "who pays for this and why now." The draft states the gap honestly rather than hiding it, but it is unresolved. See OUTREACH.md.
- **Demo not yet recorded.** See BUILD-48H.md.
- DTU deferral mechanics not confirmed with the university. The location answer says so plainly rather than claiming an approval that does not exist.

Resolved since the first draft: cofounder answer, YC-event history, how-did-you-hear, and the revenue answer (the invented arithmetic was deleted rather than replaced, on Fable's advice that fake precision is worse than an honest "I do not have a defensible number yet").
