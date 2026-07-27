# CLAUDE.md — YC Fall 2026 application project

You are the orchestrator for a YC Fall 2026 application. Read STATE.md before doing anything else. It contains every idea already killed and why. Do not re-litigate a dead idea.

## Goal

Produce ONE idea, drawn from the YC Fall 2026 RFS list, that survives adversarial verification, plus the full application package: written application answers, 60-second founder video script, PRD, and a 48-hour build plan for the demo.

## Hard deadline

July 27 2026, 8:00 PM PT = July 28 2026, 08:30 IST. Verified from ycombinator.com/apply: "The deadline to apply on-time is July 27 at 8pm PT; if you apply before the deadline, you will get a decision by August 28." Batch runs October to December, in person in San Francisco.

## Founder profile (fixed constraints, do not propose ideas that violate these)

- Solo. Indian citizen, based in India. Not a US person.
- Strong full-stack web plus AI agent developer: Next/React, TypeScript, APIs, LLM orchestration, MCP servers, GitHub Apps, browser automation, CI pipelines.
- Real scar tissue in: AI agent tooling and MCP servers, scraping and browser automation at scale, hackathon and side projects shipped.
- No capital, no cofounder, no users, no hardware, no enterprise sales ability, no access to regulated-industry or field-industry buyers.
- Can ship a genuinely working demo in about 2 days.
- Wants top-down ideas from the Fall 2026 RFS list specifically.

## Cost rules (the user is quota-constrained; this is not optional)

1. **Bulk web reading goes to Firecrawl.** Use the firecrawl skills (`firecrawl-search`, `firecrawl-scrape`, `firecrawl-crawl`, `firecrawl-company-directories`, `firecrawl-competitive-intel`, `firecrawl-deep-research`). Firecrawl uses the user's own API credits (free plan, 1000/month: 1 per scrape, 2 per search) and does NOT consume the session WebSearch budget. Check `firecrawl credit-usage` before bulk operations. Avoid `crawl` and `monitor` on large sites (50+ credits).
2. **The session WebSearch budget is 200 calls, shared across the main thread and every subagent.** It was exhausted in the previous session and that was the single biggest bottleneck. Treat it as scarce. Prefer Firecrawl.
3. **Research and grunt work goes to free or cheap workers**: `glm-worker` and `opencode-worker` (open-source models via CLI, effectively free), then `haiku`. Use `sonnet` only for judgment work: ranking, synthesis, copywriting, adversarial refutation that decides an outcome. Never use opus/fable subagents for bulk reading.
4. **Never read raw web pages into the main context.** Summaries in, raw out. The orchestrator plans and decides; subagents execute and read.
5. Batch independent subagents into ONE message so they run concurrently.

## Fable checkpoints (required)

Invoke the `fable-mind` skill at the start of substantive work. Additionally, spawn an Agent with `model: fable` for a judgment checkpoint at each of these moments:
1. After the first research round, before narrowing.
2. Before committing to the final idea.
3. After the application draft exists, to attack the draft.

Ask Fable to find what is wrong with the reasoning, not to validate it. Fable's previous call was correct: it killed Multiplayer AI before the evidence did.

## Verification rules (learned the hard way)

- **Every subagent finding is unverified until checked.** Multiple agents in the previous session produced confidently wrong facts. See the CORRECTIONS section in STATE.md for known fabrications.
- **Never put an agent-sourced funding figure, ARR number, or customer count into the application.** Verify against a primary source or drop it.
- Any claim that will appear in the application must survive the test: could a YC partner falsify this with one Google search? The previous frontrunner died exactly this way (APIContext already sold the claimed differentiator).
- Run an adversarial refuter against the chosen idea, explicitly instructed to default to rejection, before writing any pitch copy.
- When two agents disagree, neither is trusted until a third resolves it with a primary source.

## The seven hard filters

Every candidate idea must pass all seven, explicitly:

- **F1 PAIN EVIDENCE**: real, quoted, linked 2025-2026 complaints. Not a thesis, not an analogy. A partner's essay is not evidence of pain.
- **F2 EXISTING BUDGET LINE**: someone already spends money on this under a name you can identify.
- **F3 NO TRUST WALL AT STEP ONE**: first version must not need production repo write access, wallet access, PII, PHI, or regulated data from an unknown vendor.
- **F4 SELF-SERVE DISTRIBUTION**: first ten users reachable online this week, named specifically.
- **F5 DIFFERENTIATION THESIS** (corrected 2026-07-26; the old "NOT TAKEN" wording was wrong and killed ideas it should not have): closest funded competitors named, plus a specific thesis about what they are all overlooking. The test is NOT "does a competitor exist" but "if I described my exact pitch sentence to that competitor's team, would they say 'yes, that's us' or 'huh, we don't do that'". Paul Graham: "A crowded market is actually a good sign." YC funds direct competitors in consecutive batches (Firecrawl S22, Bytebot S21, Reworkd S23, Riveter F24, Interfaze S26). See the F5 CORRECTION section of STATE.md.
- **F6 TWO-DAY DEMO**: a filmable working artifact, not a mockup.
- **F7 COMPOUNDS**: credible reason it is not bundled free within a year. "Proprietary data" only counts if the data has a network effect or is genuinely hard to collect. **CHECK THIS FILTER FIRST.** It is what actually kills ideas in agent tooling: four died to "the platform ships it free" (MCP testing twice, cloud-spend auto-kill, and the agent action gate, where Claude Code's PreToolUse hooks already block dangerous tool calls and 8 free OSS repos ship the same product with a dashboard). Also check whether the underlying data is already a free official API, which killed recall monitoring (CPSC, FDA, EU Safety Gate).

## Reporting rules

The user wants visibility. After every research round, report per-idea status in a compact table: idea, RFS topic, score, verdict, what killed it. Update `ideas.csv`. Do not report an idea as alive if it failed a filter.

## Style

Terse, evidence-first, verdict in sentence one. No em-dashes. No AI tells (delve, leverage, seamless, robust, "it's worth noting", "not just X but Y"). State what is unverified. Do not claim done without the check.
