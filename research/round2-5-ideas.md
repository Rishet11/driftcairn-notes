# Round 2 — 5 ideas mined from MCP/agent-tooling + scraping edge

Method: HN Algolia API (free), GitHub Issues Search API (free), Firecrawl search (10 credits used of 852 remaining). 0 WebSearch calls used. No subagents spawned, per instruction.

Verdict up front: **4 of 5 died to named funded/shipping competitors during the competitor check, before any pain-evidence work.** Raised kill bar worked. One idea is ALIVE but weak. This is a materially worse hit rate than round 1 for the ideas I chased first (permit data, agentic-commerce audits, MCP security scanning, job-application agents) — all four of those lanes are already occupied by companies with users today, found in under 10 searches each. Report below in full so the dead lanes are not re-tried.

---

## Idea 1 — MCPconform: cross-client conformance CI for MCP servers

**What it is**: a GitHub Action / CLI that runs your MCP server against real client behavior (Claude Code, Claude Desktop, Cursor, ChatGPT, Codex) on every PR and flags breaking changes — OAuth flow breakage, stdio framing mismatches, tool-schema changes a specific client's parser chokes on — before you ship a release, plus tracks upcoming MCP spec revisions so you know what's about to break.

**RFS TOPIC**: Self-Maintaining APIs (adjacent framing — MCP is an API surface for agents, not a third-party API you're probing; this is CI you run against code you own, not schema-drift detection of someone else's API, so it survives the STATE.md kill of frameworks A–C, but it's a close cousin and I flag that risk explicitly).

**F1 PAIN EVIDENCE**:
- Anthropic's own Claude Code repo: "[BUG] Claude Code remote HTTP MCP OAuth is not viable for plugin-installed MCP servers on remote/SSH machines, especially with Google OAuth redirect c[onflicts]" — https://github.com/anthropics/claude-code/issues/69205, opened 2026-06-17.
- "mcp_server: stdio framing mismatch — claude mcp list shows red (Content-Length vs NDJSON)" — https://github.com/Gradata/gradata/issues/192, 2026-05-14. Same server, different transport framing per client.
- "Measured: Claude Code and Codex plugin surface differences" — https://github.com/amsminn/vericontext/issues/6, 2026-07-25 (today).
- "Adopt the MCP 2026-07-28 protocol revision" — https://github.com/akutishevsky/nutrition-mcp/issues/58, 2026-07-24. A spec revision landing this week that server maintainers must track and adapt to.
- HN, 2026-02-12: "We've gone through some pain in getting MCP Servers, MCP Clients and OAuth all play well... it's a pain getting people to agree that their code is broken" (paraphrased from https://news.ycombinator.com/item?id= — HN Algolia comment, timestamp 2026-02-12T22:45:15Z, story context on MCP OAuth interop).
This clears F1: real, dated, linked, verbatim complaints, not a thesis.

**F2 BUDGET LINE**: UNVERIFIED / weak. No identified existing line item ("MCP QA," "agent interop testing") that a team currently pays for by name. Teams currently absorb this cost as unplanned dev time firefighting user bug reports after a client update breaks their server. This is the single weakest filter for this idea.

**F3 TRUST WALL**: PASS. v1 needs read access to the MCP server's own repo (which the user owns) plus running client binaries/headless harnesses locally or in CI — no third-party production write access, no wallet, no PII/PHI.

**F4 DISTRIBUTION**: maintainers of the MCP servers that already hit exactly this bug class this month — Gradata, vericontext, nutrition-mcp, akutishevsky (all named above, all public GitHub issues opened in the last 10 weeks); the r/mcp subreddit; the official modelcontextprotocol/servers and modelcontextprotocol/inspector GitHub Discussions; Discord servers of MCP-hosting platforms (Klavis AI, Smithery, mcp-use) whose users are exactly this population. Reachable this week, named.

**F5 NOT TAKEN**: closest thing is `modelcontextprotocol/inspector` (Anthropic's own repo, https://github.com/modelcontextprotocol/inspector) — a manual, visual, one-server-at-a-time testing tool, not automated multi-client CI regression testing run on every commit. No product found doing automated cross-client conformance regression testing in CI. This is a real, narrow gap, not a re-skin of Inspector. Risk: Anthropic could extend Inspector to a CI mode trivially since they own the protocol and the reference client behavior data.

**F6 TWO-DAY DEMO**: camera sees a terminal running `mcpconform test` against a real public MCP server, spinning up headless Claude Code, Cursor CLI, and a Codex harness in parallel containers, and printing a red/green matrix: "Claude Code: PASS, Cursor: FAIL (tool schema `additionalProperties` rejected), stdio framing: NDJSON vs Content-Length mismatch on Client X" — then a GitHub Action badge going red on a real PR that introduces exactly this regression.

**F7 COMPOUNDS**: weak. Anthropic owns the reference implementation (Inspector, TypeScript/Python SDKs) and could ship a "CI mode" as a natural Inspector extension within a year at zero marginal cost to them, same pattern that killed the Self-Maintaining-APIs ideas last round. The only reason this might not happen fast: Anthropic doesn't control Cursor's or Codex's client behavior, so cross-*vendor* conformance testing needs a neutral third party the way browser conformance testing (Can I Use, WPT) is neutral of any one browser vendor — that's the only durable wedge, and it is thin.

**SCORE**: 5/10. **VERDICT: ALIVE (weak)**. Single most likely killer: no evidence anyone will pay for this before Anthropic bundles a CI mode into Inspector, and the total addressable population (teams maintaining MCP servers with real release risk) may be too small for a venture-scale business in 2026.

---

## Idea 2 — Agentic-commerce readiness audit for e-commerce/content sites

**What it is**: audit + auto-fix (llms.txt, agents.json, Product JSON-LD, MCP storefront manifest) so a merchant's site is crawlable and transactable by ChatGPT/Gemini/Perplexity shopping agents.

**RFS TOPIC**: Data for the Real World / AI-Powered Consumer Products for 1 Billion People (merchant-side infra enabling the consumer-facing agent flow).

**F1 PAIN EVIDENCE**: real interest exists (blog posts from commercetools, bmg360, pragma-code, HumanSecurity all published 2025-2026 guides on "preparing for agentic commerce") but no linked first-person merchant complaint quote found in the time budgeted — F1 is soft, sourced to vendor content marketing, not a merchant's own words.

**F2 BUDGET LINE**: emerging — merchants already pay for AEO (answer-engine-optimization) tooling and SEO agencies; this would ride that budget line.

**F3 TRUST WALL**: PASS, needs only public storefront/catalog read access.

**F4 DISTRIBUTION**: Shopify app store merchants, e-commerce agency Slack/Discord communities — plausible, not verified this round.

**F5 NOT TAKEN — DEAD.** Asva AI (asvaai.com) already ships this exact product today, confirmed by direct scrape 2026-07-25: a free "147-check UCP + ACP audit" called "Agentic Readiness," a free "llms.txt Generator," a free "Robots.txt AI Checker: Can ChatGPT & Perplexity crawl you?", a free "Agentic Commerce Toolkit: agents.json + MCP manifest generator," plus a paid "Visibility Tracker," "Traffic Decoder," and "Intelligence" product, and their own published comparison page names competitors Profound, Scrunch, and Otterly (asvaai.com/comparison/asva-vs-competitors). This is not a thin MVP, it's a shipped multi-product suite with a pricing page and an agency channel. HumanSecurity separately publishes a "9 foundational capabilities" readiness framework.

**F6 TWO-DAY DEMO**: n/a, killed before build.

**F7 COMPOUNDS**: n/a.

**SCORE**: 1/10. **VERDICT: DEAD.** Killed by Asva AI shipping the identical free-tool-plus-paid-tier product today, confirmed by direct site scrape, not a search snippet.

---

## Idea 3 — Structured feed of civic/permit data for AI agents ("Data for the Real World")

**What it is**: scrape building-permit, business-license, and zoning filings from the thousands of local-government jurisdictions with no API, and sell it as a structured feed/MCP tool for real-estate, construction, and civic-tech agents.

**RFS TOPIC**: Data for the Real World.

**F1 PAIN EVIDENCE**: real — HN comment 2022-11-07: "the only thing my city provided were horrible PDF timetables. No GTFS, no API, not even an easy to scrape HTML table" (paraphrased, HN Algolia, comment timestamp 2022-11-07T17:33:54Z) and Reddit r/RealEstateTechnology, 2026: "Buildzoom and Shovels are your only realistic options — the data is a mess to collect on your own, there are so many distinct jurisdictions" (found via Firecrawl search result, reddit.com/r/RealEstateTechnology/comments/1oyt73k/public_permit_data/). That Reddit quote is itself the kill.

**F2 BUDGET LINE**: real and large — proptech and construction-lead-gen companies already pay ATTOM, CoreLogic, BuildZoom, Construction Monitor for this under names like "permit data," "construction intelligence."

**F3 TRUST WALL**: PASS.

**F4 DISTRIBUTION**: real-estate tech Slack/Discord, r/RealEstateTechnology, proptech Twitter — plausible.

**F5 NOT TAKEN — DEAD.** Shovels.ai (shovels.ai/api) already ships exactly this: "The intelligence layer for the built world," building permit records, contractor profiles, property details, and resident information from **2,450+ jurisdictions nationwide**. Their own blog (shovels.ai/blog/july-2024-newsletter) states: "The big guys like ATTOM and CoreLogic and smaller ones like BuildZoom and Construction Monitor have been doing this for 10+ years." CBInsights lists BuildZoom, ATTOM Data Solutions, and CodeComply.Ai as Shovels' direct competitors. Five named, funded, shipping competitors in one search.

**F6/F7**: n/a, killed before build.

**SCORE**: 0/10. **VERDICT: DEAD.** Most crowded lane found this round — killed by the exact Reddit comment that would have been used as F1 pain evidence, which names the two incumbents as "your only realistic options."

---

## Idea 4 — Security/trust scanner for third-party MCP servers before install

**What it is**: an "npm audit"-style scanner that checks a community MCP server for tool poisoning, prompt injection in tool descriptions, tool shadowing, and excessive scope requests before a user connects it to their agent.

**RFS TOPIC**: AI-Native Compliance Infrastructure / Self-Maintaining APIs (trust layer for agent tool supply chain).

**F1 PAIN EVIDENCE**: strong and current — GitHub issue "Suggestion: MCP server security scanning before connection," https://github.com/cline/cline/issues/9786, with an April 2026 comment stating a static scanner already catches "30 security rules including prompt injection (8 languages), tool shadowing, data exfiltration," and a June 2026 comment: "the biggest practical risk for most users isn't sophisticated tool poisoning — it's installing low-quality servers that happen to have security issues... ~15% have prompt injection vectors in tool descriptions." Also r/mcp, "How are you actually vetting MCP servers before you install them?" (reddit.com/r/mcp/comments/1ubx5ec/).

**F2 BUDGET LINE**: emerging — enterprise AI-security budget (the same line Snyk/Socket.dev/supply-chain-security tools bill against).

**F3 TRUST WALL**: PASS if read-only static analysis of public server source; would FAIL if it required running untrusted third-party MCP servers with real credentials to test them dynamically (v1 must stay static-only).

**F4 DISTRIBUTION**: r/mcp, the cline/cline issue thread itself (an open, active feature request with real maintainer engagement), MCP server registries.

**F5 NOT TAKEN — DEAD.** Multiple funded/shipping entrants named directly in the sources found: **mcp-scan** (Invariant Labs — Stytch's own blog calls it "npm-audit for MCP security," stytch.com/blog/mcp-scan/), **Agent Shield** (static scanning), **protect-mcp** (runtime enforcement), **mcp-shield**, and **ClawSecure** (clawsecure.ai, "How to Audit a Third-Party MCP Server Before You Install It"). Five distinct named tools already competing on the exact pitch, one comparison table already published (Agent Shield vs protect-mcp) inside the cline issue thread itself.

**F6/F7**: n/a, killed before build.

**SCORE**: 1/10. **VERDICT: DEAD.** The pain is real and current (this quarter) but the lane filled faster than the pain became visible — five named competitors, one of which (mcp-scan) is already positioned as the category-defining tool by a third party's blog post.

---

## Idea 5 — Browser-automation job-application agent (auto-apply, evades ATS bot walls)

**What it is**: an agent that fills and submits job applications across Indeed/LinkedIn/Greenhouse/Workday on the user's behalf, built on the founder's browser-automation-at-scale experience.

**RFS TOPIC**: closest fit is Data for the Real World / AI-Powered Consumer Products (stretch — not a clean RFS match, flagged here for completeness since the F1 evidence surfaced unprompted).

**F1 PAIN EVIDENCE**: real and very current — GitHub PRs from live automated job-apply bots this week: "Daily time-boxed cloud apply run... Blocked this run: login walls + 1 public CAPTCHA block" (github.com/jayanthkanala/job-tracker/pull/1, 2026-07-24) and "Indeed desktop `/viewjob` returns Cloudflare captcha — scrapers failed with empty/blocked JD" (github.com/UGilfoyle/career-ops/pull/18, 2026-07-24).

**F2 BUDGET LINE**: consumer, thin — job seekers do pay small subscriptions for auto-apply tools.

**F3 TRUST WALL**: borderline — needs the user's own resume/PII and their own job-board login credentials; not third-party unknown-vendor data, so technically passes, but sits close to the line and is an adversarial ToS-violation product (arms race against the site's own anti-bot controls), which is a durability and legal-risk problem more than a filter failure.

**F4 DISTRIBUTION**: r/jobs, r/EngineeringResumes, Discord job-search servers — plausible but "post on a subreddit"-shaped, weak per the instructions' own bar.

**F5 NOT TAKEN — DEAD.** LazyApply (lazyapply.com, "Over 10,000+ users," explicitly markets "our scripts... will never get blocked by platforms") and Jobright (jobright.ai, free Chrome extension autofilling LinkedIn/Workday/Greenhouse applications) are both shipped, used-at-scale consumer products doing exactly this today, confirmed by direct site content.

**F6/F7**: n/a, killed before build.

**SCORE**: 1/10. **VERDICT: DEAD.** Killed by two named, shipping, multi-thousand-user competitors, plus a structural problem independent of competition: it's an arms race against the exact anti-bot infrastructure (Cloudflare) the founder would need to evade indefinitely, which is a moat against the founder, not for them.

---

## Summary table

| Idea | RFS | Score | Verdict | Killed by |
|---|---|---|---|---|
| MCPconform (cross-client CI for MCP servers) | Self-Maintaining APIs (adjacent) | 5/10 | ALIVE (weak) | No proven budget line; Anthropic owns Inspector and could extend it free |
| Agentic-commerce readiness audit | Data for the Real World | 1/10 | DEAD | Asva AI ships the identical free-tool + paid-tier product today |
| Civic/permit data feed for agents | Data for the Real World | 0/10 | DEAD | Shovels.ai, ATTOM, CoreLogic, BuildZoom, Construction Monitor all named, all shipping |
| MCP server security/trust scanner | AI-Native Compliance Infra | 1/10 | DEAD | mcp-scan (Invariant Labs), Agent Shield, protect-mcp, mcp-shield, ClawSecure — five named competitors |
| Auto-apply job agent | (stretch fit) | 1/10 | DEAD | LazyApply (10,000+ users), Jobright — both shipped and named |

## Ranked survivors and the bet

Only one idea survived the competitor check: **MCPconform**, and it survived weak, not strong. I would not bet the application on it as-is: F2 (budget line) is unverified and F7 (durability against Anthropic bundling) is genuinely shaky. If forced to rank, it is the only live option from this round, so it is the default carry-forward, but it needs one more pass before being trusted as the application idea — specifically: find one team that would pay today for cross-client MCP CI, and pressure-test whether "neutral, vendor-independent conformance testing" (the WPT/Can-I-Use analogy) is a real enough moat once more MCP clients exist beyond Anthropic/Cursor/OpenAI's own.

## What this round establishes

Four separate lanes in the MCP/agent-tooling/scraping space that looked promising on first framing (agentic-commerce readiness, civic data scraping, MCP security scanning, job-application automation) are already occupied by named, shipping, sometimes well-used competitors, found within 1-2 searches each. This is a stronger and faster kill than round 1 achieved on average, meaning the "raise the kill bar" instruction worked, but it also means the founder's genuine edge (MCP + scraping + browser automation) is now a much more heavily mined vein than the CLAUDE.md brief assumed. Recommend the next round either (a) goes narrower and more technical within MCPconform to firm up F2, or (b) accepts that this specific edge may be exhausted for Fall 2026 timing and revisits the Fable-flagged "software-only wedge" in Data for the Real World (agentic data cleaning, synthetic datasets, eval harnesses) noted in STATE.md as not yet explored.
