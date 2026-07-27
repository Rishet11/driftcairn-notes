# Paste this into a fresh Claude Code session

Run it from `/Users/rishetmehra/Desktop/YC-F26` so CLAUDE.md loads automatically.

---

I am applying to YC **Fall 2026**. Deadline July 27 8pm PT (July 28 08:30 IST) — under 30 hours. Read
`CLAUDE.md` and `STATE.md` fully before doing anything. `ideas.csv` has 37 dead ideas with exact kill
evidence. Do not re-propose or re-litigate any of them.

You are the orchestrator: you plan and decide, subagents execute and read. Never pull raw web pages into
your own context.

## Read these three things first, in order

1. `REVIVE.md` — the triaged list of revivable ideas and the research plan. START HERE.
2. `STATE.md` — especially the **F5 CORRECTION** (my old "a competitor exists so it's dead" standard was
   wrong; PG says a crowded market is a good sign; YC funds direct competitors in consecutive batches) and
   the **verified founder profile** (my real CV and GitHub, with actual npm download numbers).
3. `research/refute-agent-action-gate.md` — how the last leading idea died.
4. `research/yc-form-actual.md` — the real form, verbatim.

## The single most important lesson from 37 kills

**F7 (platform bundles it free) is what kills ideas in agent tooling, not F5.** Four ideas died to
"Anthropic/AWS/GitHub ships this free" — MCP testing twice, cloud-spend auto-kill, and the agent action
gate (Claude Code's PreToolUse hooks already block dangerous tool calls, and 8 free OSS repos ship the
same thing with a dashboard). **Answer F7 FIRST on any candidate, before spending research on F1 or F5.**

Second lesson: every one of the 37 was generated top-down from the RFS list, which guarantees no private
information. The only candidate with real substance came from my own shipped work. Mine my CV and GitHub
(both summarized in STATE.md) before inventing anything.

## What I want

ONE idea I can actually apply with, then the full package: application answers for every question on the
real form, a 60-second founder video script, a PRD, a 48-hour build plan, landing page copy, and an
outreach doc. **Documents only — do not write demo code, do not build or deploy a landing page.** The build
plan is a spec I execute myself.

## Sequence

**Step 0.** I still need to paste the **founder profile form** (the "Complete my profile" link on the main
application — it's a separate form nobody has captured). Ask me for it early.

**Step 1.** Read `REVIVE.md`. It already triages which of my 39 kills died ONLY on the old too-strict F5
standard, ranks them into tiers, gives the corrected-F5 question for each, and names the research plan and
the filter most likely to kill each one. Execute the research plan at the bottom of that file: one cheap
parallel worker per Tier 1 and Tier 2 candidate, each told to answer F7 FIRST and stop early if F7 fails.
Report a table of results.

**Step 2.** In parallel with Step 1, generate new candidates **bottom-up from my actual experience**, not
from the RFS list. The raw material, all verified: I ingested 10,000+ articles/day at Zanista AI through
paywalls and login/auth with Scrapy/Playwright/Selenium, writing parsers over inconsistent JSON and schema
validation that cut manual cleanup to near zero. I published `codex-spend` (645 npm downloads/month), which
parses OpenAI Codex's local SQLite and JSONL logs across multiple undocumented storage-format variations to
report token burn with prompt-caching discounts — **I built it because my own agent bills shocked me and
nothing told me where the money went.** I built `spaceatc`, a multi-agent LangGraph system with a
human-in-the-loop approval gate and a deterministic safety check. I built `VidWise` with retrieval-drift
tracking and RAGAS evals. I built `LeadPilot`, scraping Google Maps/Instagram into 5,000+ normalized records.
I want to work on: AI agent infrastructure and tooling, scraping and web data at scale, or multi-agent
systems with human approval gates.

**Step 3.** Adversarial refuter (sonnet) on the leader, defaulting to rejection, attacking F7 first and then
the single most load-bearing factual claim.

**Step 4.** Fable checkpoint (`model: fable`), instructed to find what is wrong, not to validate. Then commit.

**Step 5.** Write the package. Every factual claim verified against a primary source or removed. STATE.md
lists 11 specific fabrications and unverified claims from prior sessions — do not reuse them.

## Cost rules, strictly enforced

- Bulk scraping and search go to **Firecrawl** (`/opt/homebrew/bin/firecrawl`, ~740 credits left; `scrape`=1,
  `search`=2 and returns content, JSON/extract mode=+4/page so avoid it; no `crawl`, no `monitor`).
- **Free and unlimited, use heavily:** `curl 'https://hn.algolia.com/api/v1/search?query=X&tags=comment'`,
  `api.github.com/search/issues`, `registry.npmjs.org`. **Reddit's .json endpoints 403 and Firecrawl cannot
  scrape Reddit** — use `firecrawl search "site:reddit.com <query>"` instead.
- Research and grunt work go to `glm-worker`, `opencode-worker`, and haiku. `sonnet` only for judgment:
  ranking, synthesis, refutation, copywriting. Never opus/fable for bulk reading.
- Batch independent subagents into ONE message. **End every worker prompt with "do not spawn subagents;
  return what you have"** — that fixed the deadlocks from session 1.
- **Read workers' primary quotes, not their verdict paragraphs.** Three workers last session claimed an open
  gap that verified evidence contradicted.

## My constraints

Solo. Indian citizen in India, not a US person. **Student at DTU until 2027** — I chose Fall 2026 anyway and
will relocate to SF for the batch; don't re-litigate the batch choice. Strong full-stack web and AI agent
developer (Next/React, TypeScript, Python, LLM orchestration, LangGraph, MCP servers, browser automation,
scraping at scale, CI). No capital, no cofounder, no users of the pitched product, no revenue, no legal
entity, no hardware, no enterprise sales, no regulated-industry access. Real assets people keep forgetting:
645 monthly npm downloads on codex-spend, 262 on omx-cmd, two live Hugging Face demos, 5x national hackathon
winner, rank 27 of 16,000+ in Google PromptWars, and Co-Head of E-Cell DTU (500+ members, ran a
40,000-footfall summit) which is a genuine distribution channel.

## Reporting

Lead every reply with the verdict, not the process. After every round give me a compact table: idea, RFS
topic, score, verdict, what killed it. Update `ideas.csv`. Never call an idea alive if it failed a filter.
Ask me as many questions as you need — my answers have been more valuable than the research.
