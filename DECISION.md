# DECISION.md — YC Fall 2026 application

Written 2026-07-26, session 3. Source of truth: BRIEF.md. Do not add any fact not in BRIEF.md.

---

## 1. The committed idea

When an AI provider ships a breaking SDK or API change, we detect it against your actual codebase and generate the migration, as a local CLI and a GitHub Action that runs in your own CI.

**50-character description candidates** (working name MOLT, founder may change). Counts verified with `printf '%s' "TEXT" | wc -c`. Consolidated to match APPLICATION.md.

| # | Description | Chars | |
|---|---|---|---|
| 1 | MOLT: your code, patched when AI SDKs break | 43 | **RECOMMENDED (Fable's suggestion)** |
| 2 | MOLT: auto-fixes your code when AI SDKs break | 45 | |
| 3 | We patch your code when AI SDKs break | 37 | |
| 4 | Detects AI SDK breaking changes, fixes your code | 48 | |
| 5 | MOLT: migration codemods for AI SDK changes | 43 | |
| 6 | CI bot that fixes broken AI SDK calls | 37 | |

---

## 2. Why this idea won: the seven filters

**F1, pain evidence: PASS.** Eleven quoted, linked, dated 2025-2026 complaints, spanning Stripe, Cloudflare, PostHog, OpenAI, and smaller OSS libraries. Best single piece: HN user egorfine on Stripe shipping two breaking major SDK versions in roughly one week, "I dread every time they release a new SDK version because for me it means only more work for zero value... I have finally gave up and created another SDK for Stripe from scratch." (https://news.ycombinator.com/item?id=47830575). That is a developer describing the exact remediation labor MOLT automates, in public, unprompted.

**F2, existing budget line: WEAK, honestly.** No company today pays a named vendor for "fix my code when a third-party API breaks." The current budget line is invisible engineering hours, not a line item. This is the filter we do not pass cleanly. Fable's framing: we are proposing to make an existing hidden cost into a line item, not tapping a line item that already exists. The application must say this directly rather than dress it up. Requirement before submission: one real pilot user, because without one the application dies on "who pays for this and why now."

**F3, no trust wall at step one: PASS.** Tier 1 is a local CLI, code never leaves the developer's machine, zero credentials, zero OAuth. Tier 2 is a GitHub Action running on the customer's own `GITHUB_TOKEN`, scoped to a single workflow run, auto-expiring, declared in the customer's own YAML, revocable by deleting one file. No standing credential is ever held by the founder. (Note: a GitHub App with "PR-only" scope does not exist; opening a PR needs `contents: write` plus `pull_requests: write`, which reads as full push access to any security reviewer. The architecture deliberately avoids this by not building a GitHub App at all.)

**F4, self-serve distribution: PASS, conditionally.** First ten users are reachable this week as developers actively burned by AI SDK churn, findable in the same HN threads that supplied F1 evidence (egorfine, freedomben, and adjacent commenters), plus AI-startup engineering teams on X and in the codex-spend user base. TODO-VERIFY: exact outreach list and confirmation they will try the CLI; not yet executed.

**F5, differentiation thesis: PASS.** Closest funded/notable players named in four groups (detection-only, code-remediation-but-not-third-party-APIs, provider-side SDK generation, dependency tools). None of them, described this exact pitch sentence, would say "yes, that's us." Best evidence: Optic did detection only and was acquired by Atlassian, archived 2026-01-12; Stainless did provider-side SDK generation and was acquired by Anthropic, announced 2026-05-18, winding down its hosted SDK products. Both exits vacate the lane rather than fill it. Nobody today joins detection with consumer-side remediation.

**F6, two-day demo: PASS.** A filmable working artifact is achievable: CLI runs against a real repo with a known AI SDK breaking change (e.g. an older stripe-node or OpenAI SDK call), detects the break, generates a diff, and a GitHub Action does the same inside a sample repo's own CI. Two days is enough for one working provider (one SDK, a handful of breaking-change patterns), not a general corpus.

**F7, compounds: PASS, with the moat named honestly.** CHECKED FIRST per project rules. The moat is maintenance effort, not a network effect and not genuinely-hard-to-collect data. A funded competitor, or Postman (owner of Akita and the API Network), could redo the top 20 providers in weeks. What does hold: GitHub/Copilot cannot trivially ship this because it requires knowing each provider's change semantics, which GitHub does not inherently possess. Anthropic absorbing Stainless and winding down its hosted SDK products vacates this lane rather than occupies it. The argument that must never be made: that this is defensible proprietary data with a network effect. It is not, and a partner will see through it in one question.

---

## 3. What it is NOT

- **NOT provider-side SDK generation.** That is Speakeasy, Fern, the late Stainless. They serve the API provider, regenerating and publishing SDKs from the provider's own spec changes. We serve the consumer, the developer whose calling code broke.
- **NOT detection-only.** That is oasdiff, Bump.sh, APIContext, the late Optic. They tell you something broke. They do not touch your code.
- **NOT dependency version bumping.** That is Dependabot, Renovate. They bump a version number in a manifest; they do not rewrite the calling code for a breaking semantic change.
- **NOT framework or language migration.** That is OpenRewrite, Moderne. They migrate your code across framework or language versions (Java 8 to 17, Spring Boot), not against a third-party API's breaking change.

The product is the join of detection and remediation, aimed at the API consumer's calling code. This is the differentiation thesis: that join does not exist today, for any category above.

---

## 4. The competitive map

| Group | Who | What they do | What they don't do |
|---|---|---|---|
| 1. Detection only | oasdiff, Bump.sh, APIContext, TestSprite, (late) Optic | Flag breaking changes, diff schemas, alert on drift | Fix your code |
| 2. Code remediation, not third-party APIs | OpenRewrite, Moderne, Codemod.com, Grit.io | Rewrite code at scale, framework/language upgrades | Ship recipes for third-party API breaking changes |
| 3. Provider-side SDK generation | Stainless (acquired by Anthropic, winding down), Speakeasy, Fern | Regenerate the PROVIDER's own SDK from spec changes, open a PR in the provider's repo | Touch the consumer's calling code at all |
| 4. Dependency tools | Renovate, Dependabot, GitHub Copilot Autofix, Depot, Socket.dev, Endor Labs | Bump versions, flag security issues | Semantic fixes for breaking API behavior |

**One-sentence thesis on what everyone is overlooking:** every player in the market optimizes for one side of the transaction, the provider's spec or the consumer's dependency manifest, but nobody maintains a corpus of historical third-party breaking changes paired with consumer-side migrations, so the actual remediation labor described by developers in F1 is still done by hand, every time.

---

## 5. The two ideas that lost

**Off-Amazon counterfeit monitoring.** Scored 6.5. Passed all seven filters. Killed anyway: zero founder domain fit (no brand-protection or IP background) and a proven $49/mo price ceiling in the market, too low to build a venture-scale business on with no existing wedge.

**Local-run authenticated scraping.** Scored 6. Killed by weak F1: no real pain quotes existed to back the premise. Everything else about the idea was structurally sound, but the evidence bar failed at the first filter.

---

## 6. Open risks, stated plainly

- **F2 has no named payer.** Nobody today writes a check to a vendor for this category. The founder is proposing to create a budget line, not fill an existing one. This is a real weakness, not a framing problem.
- **The moat is maintenance effort, not a network effect.** A well-funded competitor, or Postman leveraging Akita and the API Network, could replicate coverage of the top 20 providers in weeks. There is no proprietary data advantage and no network effect to claim.
- **The RFS names the provider as the buyer; this pitch sells to the consumer.** Fall 2026 RFS category "Self-Maintaining APIs" reads as "enable API providers to automatically update customer codebases." The committed strategy inverts that, selling to the developer being broken, not the provider doing the breaking. This must be explained in the application as a deliberate choice, not glossed over.

---

## 7. What must happen before submission

1. One real pilot user or paying customer, to answer "who pays for this and why now" with a fact instead of a thesis.
2. The separate YC founder-profile form ("Complete my profile") still needs to be completed; it has been requested from the founder twice and is not yet captured.
3. The 60-second founder video filmed, per YC's instruction: introduce yourself, explain what you're doing and why, no screenshots or postproduction.
