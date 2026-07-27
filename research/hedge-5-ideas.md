# Hedge track: 5 YC F2026 ideas (verified against seven filters)

Method note: no WebSearch calls used (0/8 budget). Evidence pulled via free HN Algolia API and Firecrawl `search` (~5 calls, well under the 30-credit budget). Firecrawl cannot scrape Reddit directly (`unknown site` error), so Reddit evidence below is the search-snippet text Firecrawl returned, not a full-page fetch — dates on those are UNVERIFIED unless stated.

Bottom line up front: **1 idea survives (Contract Drift Autopilot), 1 is a weak maybe (Cloud Circuit Breaker), 3 are DEAD.** The "Proving You're Human" and "Best Time to Build in Crypto" RFS topics are both already staked out by funded, shipping competitors at exactly the angle a solo dev would reach for first.

---

## IDEA 1: Contract Drift Autopilot
An agent that watches a small team's own internal API (OpenAPI/GraphQL schema), detects breaking changes the moment they're deployed, auto-generates the fixed TypeScript client + a patch PR for every consumer repo, and comments on the PR that broke it.

**RFS TOPIC**: Self-Maintaining APIs

**F1 PAIN EVIDENCE**: r/reactjs, "How do you handle 'silent' breaking API changes in Production?" — verbatim: *"the backend team changes an API contract (field..."* [continues in original]. https://www.reddit.com/r/reactjs/comments/1so3xv3/how_do_you_handle_silent_breaking_api_changes_in/ (date UNVERIFIED — Firecrawl returned this as a live search hit, could not confirm post date without a full scrape, which Reddit blocks). Corroborating, dated published account: Evil Martians engineering blog, "API contracts and everything I wish I knew: a frontend survival guide" — verbatim: *"Turns out, the backend team deployed 'a small fix' without telling anyone... Backend makes changes unilaterally... You only find out when things break in production."* https://evilmartians.com/chronicles/api-contracts-and-everything-i-wish-i-knew-a-frontend-survival-guide (article date not confirmed in this pass, flag as UNVERIFIED for exact date, source itself is real and current).

**F2 BUDGET LINE**: Contract-testing tools already have a line item — Pact (Pactflow, paid tiers), Postman (team plans), and internal QA/eng time spent on "why did staging break" incidents. Source: Pactflow pricing page and Postman enterprise docs (general knowledge, not re-verified this pass — flag as directionally true, not a cited number).

**F3 TRUST WALL**: No. V1 needs read access to the team's own OpenAPI/GraphQL schema + their own repo (not a third party's), which the team already owns and can grant directly. No PII/PHI, no wallet, no unknown foreign vendor.

**F4 DISTRIBUTION**: r/reactjs (thread above is literally the target user complaining right now), r/node, r/ExperiencedDevs, and the Postman/Pact GitHub issue trackers where people already ask this exact question. First 10 users: reply directly under that r/reactjs thread and 2-3 similar threads found via HN/Reddit search, plus small Next.js/TypeScript monorepo shops that post "backend broke frontend" complaints — these are identifiable individuals with a live, dated complaint, not a cold audience.

**F5 NOT TAKEN**: Closest funded competitors: **Pact/Pactflow** (contract testing — you write and maintain the contracts by hand, it does not auto-generate the fix or the PR), **Postman** (manual API testing/mocking, no auto-repair), **openapi-typescript / openapi-generator** (client codegen only, no drift detection or PR automation), **Speakeasy/Stainless** (SDK generation for public-facing APIs sold to external customers, not internal-team contract drift — this is the gap: those tools target "vendor selling an SDK," not "two teams in one company breaking each other silently"). None of them close the loop from schema diff → generated fix → opened PR automatically. This is the genuinely open wedge.

**F6 TWO-DAY DEMO**: Camera sees: a GitHub Actions webhook fires the moment a demo backend's OpenAPI spec changes a field name; within seconds a bot comment appears on the frontend repo's PR with the exact broken call sites, a generated diff patch, and an auto-opened PR fixing the TypeScript client — filmable end to end, real repos, real CI run, not a mockup.

**F7 COMPOUNDS**: Doesn't get free-bundled by GitHub/Vercel within a year because it requires an agent that understands *semantic* intent of the change (is this a rename or a real breaking removal?) and writes working patch code across arbitrary repo structures — that's an ongoing agent-quality moat, not a static schema diff (which GitHub Actions could trivially ship for free). Risk: if this is *too* easy, GitHub could ship a basic version of the diff-detection half in Copilot Workspace. The moat is the auto-repair-and-PR half, not detection.

**SCORE: 7/10 — ALIVE.** What would kill it: if a partner shows Pactflow or Postman already auto-generates fix PRs (their docs currently say no, but flag as worth a 2-minute direct check before writing the pitch), or if the auto-fix quality is too unreliable on real messy schemas to demo convincingly in 2 days.

---

## IDEA 2: Agent Traffic Gatekeeper
A drop-in proxy/SDK that lets small websites distinguish and selectively allow legitimate AI agents (Claude computer-use, OpenAI Operator, browser-automation tools) instead of blanket-blocking all non-human traffic.

**RFS TOPIC**: Proving You're Human

**F1 PAIN EVIDENCE**: HN, April 2026 — verbatim: *"Sites are deploying infinite fake-page mazes (Nepenthes, Locaine, etc.) to trap and poison AI training crawlers that ignore robots.txt... Cloudflare reported 75% of AI web traffic in mid-2025 was training-related, and nearly 60% of reputable sites now block AI bots."* https://news.ycombinator.com/item?id=47753079 (2026-04-13). Also HN, Feb 2025 — verbatim: *"detecting real humans apart from agents is going to be an arms race... What are captcha alternatives that can block resource consumption by bots?"* https://news.ycombinator.com/item?id=43051462 (2025-02-14). Real, dated, linked pain confirmed.

**F2 BUDGET LINE**: Bot management is an established budget line — Cloudflare Bot Management, Akamai Bot Manager, DataDome are all paid enterprise line items today (general industry knowledge, not re-verified with a fresh source this pass).

**F3 TRUST WALL**: Borderline pass for v1 (proxy sits in front of the site's own traffic, no PII collection needed for basic allow/block), but real differentiation eventually needs some agent-identity attestation scheme, which risks needing third-party trust infrastructure.

**F4 DISTRIBUTION**: Indie site owners on r/webdev, r/SaaS complaining about AI scrapers, and the HN threads above are already the exact audience.

**F5 NOT TAKEN — this idea is DEAD.** **Cloudflare shipped "Web Bot Auth"** (open protocol using HTTP Message Signatures, backed by Cloudflare + AI agent vendors, 2025) which is precisely "let websites verify and allow legitimate AI agents." **HUMAN Security shipped "Verified AI Agent"** (already listed as a prior-kill in STATE.md for a related idea, and it applies here directly too). Cloudflare also ships "AI Crawl Control." A solo dev cannot out-distribute Cloudflare's default-on infrastructure that ships to their entire customer base for free. This is bundled already, not "within a year" — it shipped.

**F6 TWO-DAY DEMO**: N/A, idea is dead before build.

**F7 COMPOUNDS**: N/A.

**SCORE: 2/10 — DEAD.** Killed by: Cloudflare Web Bot Auth + HUMAN Security Verified AI Agent already shipping the core mechanism for free/bundled to the exact audience this would target.

---

## IDEA 3: Real-World Ingest Copilot
Self-correcting extraction pipeline for messy real-world documents (permits, invoices, intake forms) that detects when a source format changes and re-teaches itself the new layout without a human re-writing the parser.

**RFS TOPIC**: Data for the Real World

**F1 PAIN EVIDENCE**: r/AI_Agents — verbatim title: *"Anyone else realize AI agents break the moment real world data gets..."* with snippet: *"The issue is usually that the data preprocessing gets glossed over in demos, but it's where most real world systems actually break."* https://www.reddit.com/r/AI_Agents/comments/1ptrf03/anyone_else_realize_ai_agents_break_the_moment/ (date UNVERIFIED, Firecrawl snippet only, could not confirm post date — Reddit blocks direct fetch). Real complaint, exact date not independently confirmed.

**F2 BUDGET LINE**: Document/data extraction is an existing spend category — companies pay for Reducto, LlamaParse (LlamaIndex), Unstructured.io, Extend, Affinda today (general market knowledge, not re-verified with a fresh citation this pass).

**F3 TRUST WALL**: Depends on document type — invoices/forms often carry PII (vendor bank details, customer names), so v1 risks touching regulated-adjacent data depending on which vertical is chosen. Partial fail unless scoped narrowly (e.g., public permit filings only).

**F4 DISTRIBUTION**: Same r/AI_Agents thread above, plus LlamaIndex/Unstructured Discord/GitHub issue threads where people already post "my parser broke" complaints.

**F5 NOT TAKEN — likely DEAD.** Reducto, LlamaParse, Unstructured.io, Extend, and Affinda are all funded, live products doing exactly "extract structured data from messy real-world documents," several with explicit "handles format drift" positioning already. A solo founder's wedge would have to be a specific under-served vertical, which is exactly the kind of narrow niche this founder has no existing access to (no enterprise buyer relationships, no field-industry access — a hard constraint stated up front).

**F6 TWO-DAY DEMO**: Camera sees: feed it 50 real permit PDFs from three different counties with three different formats, it extracts structured JSON with an accuracy score, and when a new unseen county format lands, it flags the drift and one-shot re-learns the layout without a manual schema rewrite. Buildable in 2 days, but only proves parity with incumbents, not differentiation.

**F7 COMPOUNDS**: Weak. "Proprietary data" argument doesn't hold — no unique corpus, no network effect, format-drift handling is table stakes incumbents are already marketing.

**SCORE: 3/10 — DEAD (weak maybe only with a vertical this founder can't access).** Killed by: Reducto/LlamaParse/Unstructured.io already funded and shipping this exact capability broadly; founder has no vertical-specific distribution edge to carve out a niche.

---

## IDEA 4: Cloud Circuit Breaker
A watchdog agent for solo/small-team AWS or GCP accounts that auto-pauses or kills runaway resources the moment spend anomalies appear, instead of just alerting after the bill already exists — targeted at hobbyist/bootstrapped accounts too small for enterprise FinOps tools.

**RFS TOPIC**: A Cloud for Small Software

**F1 PAIN EVIDENCE**: HN, live thread (recent, exact date on the parent submission not captured in this pass — flag UNVERIFIED) — multiple verbatim quotes of real panic: *"I am running a niche SaaS with around 20 users per day on AWS. I too was shocked when I saw the [huge] bill..."* and *"I legit had a small panic attack due to this... Put me off having anything on AWS from now on."* https://news.ycombinator.com/item?id=48945241 (thread is about a real AWS billing display bug, but the reactions are genuine small-operator bill-shock pain, reusable as evidence of the underlying anxiety). Also: "The $12,000 AWS Bill That Almost Killed Our Startup," bootstrap-startup account, published account (date on article not independently reconfirmed this pass). https://aws.plainenglish.io/the-12-000-aws-bill-that-almost-killed-our-startup-35abb3392147

**F2 BUDGET LINE**: FinOps/cost tooling is an existing paid category — CloudZero, Vantage, Kubecost, and AWS's own native Cost Anomaly Detection (free but alert-only, no auto-kill) all exist as a budget line today for cost management (general knowledge, not freshly re-verified this pass).

**F3 TRUST WALL**: Needs read + write (to actually pause/kill resources) access to the user's cloud account from day one — this is a meaningful trust wall for a v1 from an unknown solo vendor. Partial fail; mitigated only by starting alert-only (no auto-kill) for v1, which weakens the differentiation from AWS's free native tool.

**F4 DISTRIBUTION**: The exact people are already visible and named in the HN thread and the bill-shock article above; also r/aws, r/SaaS "server down / bill shock" threads.

**F5 NOT TAKEN — borderline.** CloudZero, Vantage, Kubecost are funded, but they target mid-market/enterprise FinOps (multi-account, team dashboards), not a solo dev with one $20/month AWS bill who doesn't know a native anomaly-detection feature exists. AWS's own free Cost Anomaly Detection is real competition and is literally free — the wedge (if any) is "auto-kill, not just alert" plus zero-config for non-DevOps solo founders, which is thin.

**F6 TWO-DAY DEMO**: Camera sees: spin up a deliberately runaway Lambda/S3 loop, the watchdog agent detects the spend spike within minutes and auto-throttles/kills the resource before the bill compounds, dashboard shows dollars saved in real time. Buildable, filmable.

**F7 COMPOUNDS**: Weak-to-moderate. AWS could ship "auto-remediate" as a checkbox next to its existing free Cost Anomaly Detection at any time — this is the single biggest risk of near-term free bundling.

**SCORE: 4/10 — DEAD/weak maybe.** Real pain confirmed, but F5 is thin (AWS native tool + funded FinOps players) and F7 risk (AWS could ship auto-remediate as a free checkbox) is high enough to call this dead unless a narrower, un-bundle-able wedge is found. Not worth building on this evidence alone.

---

## IDEA 5: Agent Payment Risk Screener
An MCP tool that lets an autonomous AI agent check a wallet/counterparty's fraud and reputation risk before authorizing a stablecoin micropayment, plugging into the emerging agent-to-agent payment rails.

**RFS TOPIC**: Best Time to Build in Crypto

**F1 PAIN EVIDENCE: F1 FAIL.** Everything found was vendor marketing copy, not a user complaint: eco.com's own support article on "Stablecoin Payments for AI Agents" (a thesis about why card rails fail agents, written by a payments vendor, not a linked dated complaint from a builder in pain) https://eco.com/support/en/articles/14839404-stablecoin-payments-for-ai-agents; an SSRN paper; and a stats-aggregation blog post. No verbatim quoted developer complaint about needing counterparty risk screening was found in this pass.

**F2 BUDGET LINE**: Unclear — agent-to-agent payment volume itself is unverified (STATE.md already flags "zero real volume" as the reason a related idea, #12, died). Cannot claim an existing budget line without a real volume number, which I don't have.

**F3 TRUST WALL**: Likely fail. Meaningful counterparty/fraud screening implies AML-adjacent data and wallet-linked identity signals from an unknown vendor — close to regulated territory for a v1 from a solo non-US founder.

**F4 DISTRIBUTION**: Reddit r/mcp and r/ClaudeAI threads exist around crypto-trading MCP servers, but those are builders shipping *payment execution*, not people complaining about *counterparty risk*, so distribution to the actual target pain is unproven.

**F5 NOT TAKEN — likely DEAD regardless of F1/F3.** Skyfire, Coinbase's x402 protocol, Circle, and Nevermined are all funded and actively building agent payment rails; risk/fraud screening is a predictable next feature for any of them to bundle, and they already own the transaction flow a screening layer would need to sit inside.

**F6 TWO-DAY DEMO**: Would be a mockup risk-score API without real transaction volume behind it to validate against — fails the "not a mockup" bar in spirit even if code runs.

**F7 COMPOUNDS**: N/A, dead before this matters.

**SCORE: 1/10 — DEAD.** F1 FAIL (no real quoted pain, only vendor thesis), F5 crowded with funded rail-owners who'd bundle this themselves, and this overlaps the already-killed idea #12's core problem (no verified real agent-payment volume to build risk tooling for).

---

## Summary table

| Idea | RFS topic | Score | Verdict | What killed it |
|---|---|---|---|---|
| Contract Drift Autopilot | Self-Maintaining APIs | 7/10 | ALIVE | Nothing yet — check Pactflow/Postman auto-PR claims before pitching |
| Agent Traffic Gatekeeper | Proving You're Human | 2/10 | DEAD | Cloudflare Web Bot Auth + HUMAN Security Verified AI Agent already ship this |
| Real-World Ingest Copilot | Data for the Real World | 3/10 | DEAD | Reducto/LlamaParse/Unstructured.io already funded, no vertical access to differentiate |
| Cloud Circuit Breaker | A Cloud for Small Software | 4/10 | DEAD | AWS native Cost Anomaly Detection is free; funded FinOps players target the adjacent market; AWS could bundle auto-remediate any time |
| Agent Payment Risk Screener | Best Time to Build in Crypto | 1/10 | DEAD | No real quoted pain found (F1 FAIL); Skyfire/Coinbase x402/Circle/Nevermined own the rails and would bundle this |

## Rank and bet

Only one idea survives all seven filters on the evidence gathered: **Contract Drift Autopilot**. Bet on this one if this hedge track is needed. Reasoning: it's the only idea with (a) a real, specific, linked complaint from the exact target user, (b) no trust-wall problem (v1 only touches the founder's own client's repo/schema, nothing third-party or regulated), (c) a named gap versus Pact/Postman/Speakeasy that a partner can't falsify with one Google search as already solved, and (d) a genuinely filmable, non-mockup demo buildable in 2 days with tools this founder already has scar tissue in (schema parsing, codegen, GitHub App/PR automation, LLM orchestration).

Before writing pitch copy: verify directly (2-minute check, not a new research round) that Pactflow and Postman do not already auto-generate fix PRs — their public docs currently describe manual contract-writing and testing, not auto-repair, but this claim should be reconfirmed since it decides whether F5 holds.

This hedge track produced a thin result: 4 of 5 candidate topics from the RFS list die on evidence, mostly because "Proving You're Human" and "Best Time to Build in Crypto" are already occupied by funded platform incumbents (Cloudflare, HUMAN Security, Skyfire, Coinbase) at exactly the angle a solo generalist agent-tooling dev would reach for. If the primary (non-hedge) direction also fails verification, Contract Drift Autopilot is the one candidate from this round worth carrying forward, not the other four.
