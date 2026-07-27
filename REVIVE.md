# REVIVE.md — ideas killed on the OLD, wrong F5 standard

Written 2026-07-26. Companion to `STATE.md` and `ideas.csv`.

## Why this file exists

For 39 evaluated ideas, F5 was applied as: **"a funded company already does this, therefore dead."**
That standard is wrong. Verified evidence:

- Paul Graham, *How to Get Startup Ideas*: "A crowded market is actually a good sign, because it means both
  that there's demand and that none of the existing solutions are good enough." And: "You don't need to worry
  about entering a 'crowded market' so long as you have a thesis about what everyone else in it is
  overlooking."
- YC funds direct competitors in consecutive batches: Firecrawl (S22), Bytebot (S21), Reworkd (S23),
  Riveter (F24), Interfaze (S26) are all web-scraping / web-data companies.
- No YC policy against funding competitors was found.

**THE CORRECTED F5 TEST.** Not "does a competitor exist" but:
> *If I described my exact pitch sentence to the named competitor's team, would they say "yes, that's us"
> or "huh, we don't do that"?*

A "yes, that's us" is still fatal. A "we don't do that" plus a reason they *structurally cannot* or *will
not* is a differentiation thesis, and that is a pass.

## THE PREREQUISITE, DO THIS BEFORE ANYTHING ELSE

**Check F7 first on every idea below.** F7, not F5, is what actually killed things in this project. Five
ideas died to a platform or a free API absorbing them:
- MCP testing, twice (Anthropic ships MCP Inspector free, owns the spec)
- Cloud-spend auto-kill (AWS Cost Anomaly Detection is free)
- Agent action gate (Claude Code's PreToolUse hooks block tool calls natively; 8 free OSS repos ship the
  same product *with* a dashboard)
- Recall monitoring (CPSC, FDA, EU Safety Gate are all free unauthenticated public APIs)

So for each revival candidate the first question is: **is the underlying data a free official API, and can
Anthropic / OpenAI / GitHub / Cloudflare / AWS / Shopify ship this in one release?** If yes, stop there and
do not spend research on F1 or F5.

Second prerequisite: an idea that failed **F1** (no linked pain quotes) or **F2** (no budget) is NOT on this
list, because the F5 correction does nothing for it. Excluded for that reason: shared live agent sessions
(zero pain evidence), Bot Shield (no quote from a buyer), PatchFleet (analogy not evidence), Counterpart,
agent payment risk screening, all MCP ideas (no budget line at all), Contract Drift Autopilot (died on F7),
SafetyFeed (died on F7 free APIs *and* F1), Sunset (F3 trust wall).

---

## TIER 1 — best revival candidates: incumbent revenue PROVES the budget

The old F5 read "incumbents exist" as fatal. Under the corrected standard it is the strongest possible F2
evidence: someone is already paying, at scale, for years. These also sit directly on the founder's verified
edge (scraping at scale, 10,000+ articles/day through paywalls and login/auth at Zanista AI).

### R1. Government tender / procurement feed
- **Originally killed by**: "TenderTiger, TenderDetail, GovTribe, HigherGov, GovTrove own this with real
  revenue and 15+ years." Score 3/10.
- **Why that was an F5-only kill**: nothing about F1 or F2 failed. 15+ years of incumbent revenue is proof
  the budget line exists and renews.
- **Corrected-F5 question to answer**: would GovTribe's team say "that's us" to your pitch sentence? They
  sell US federal contract intelligence to enterprise capture teams. What do they structurally not do?
  Candidate theses to test: (a) non-US / multi-country tenders where no aggregator has coverage, (b)
  sub-threshold small-value tenders the incumbents ignore because their buyers only care about big contracts,
  (c) an agent-consumable API rather than a dashboard for humans, (d) the matching problem (which tenders
  fit *my* company) rather than the search problem.
- **Research tasks**: F7 first — do the source portals publish free structured APIs or feeds? (US SAM.gov
  has a public API, which is a serious threat; check EU TED, India GeM/CPPP, UK Contracts Finder.) Then
  incumbent pricing, then whether anyone complains that existing tools miss their tenders.
- **Founder-fit**: high. This is exactly paywall/login/auth scraping at volume.

### R2. Civic / permit / planning data feed
- **Originally killed by**: "Shovels.ai, ATTOM, CoreLogic, BuildZoom; the F1 evidence quote itself names the
  incumbents as 'your only realistic options'." Score 0/10.
- **Why that was an F5-only kill**: a user quote naming the incumbents as the only options is simultaneously
  proof of demand AND a complaint. That was scored as a kill when it is half of a pass.
- **Corrected-F5 question**: Shovels.ai covers US building permits. What geography, permit type, or latency
  do they not cover, and *why can't they*? Coverage gaps in this category are usually structural (each
  jurisdiction is a separate bad website), which is precisely the founder's edge.
- **Research tasks**: F7 first — how many jurisdictions publish open data portals with APIs (Socrata/ArcGIS
  are common and free)? If most do, the moat is weak. Then read the original F1 quote in
  `research/round2-5-ideas.md` and find who else voiced it.
- **Founder-fit**: high, same reason as R1.

### R3. Self-storage / niche real-asset market data
- **Originally killed by**: "CoStar, Yardi Matrix and Radius+ already cover the niche." Score 4/10.
- **Why F5-only**: CoStar is a multi-billion-dollar company, which proves the budget beyond doubt. Its price
  is also famously high, which is the classic wedge.
- **Corrected-F5 question**: would Radius+ say "that's us"? Probably yes for self-storage specifically, so
  the honest move is to test a *different* under-covered asset class rather than self-storage. Which
  real-asset niche has buyers who pay but no CoStar-grade product?
- **Research tasks**: F7 first. Then CoStar/Radius+ actual pricing (was UNVERIFIED), then find the niche.
- **Caveat**: F4 is the risk. Real-asset buyers may not be reachable online this week by a solo unknown.

### R4. SMB counterfeit / brand monitoring
- **Originally killed by**: "Red Points already advertises a self-serve tier, undercutting the whitespace
  claim." Score 5/10. Note Red Points' self-serve price was recorded as **UNVERIFIED**.
- **Why F5-only**: one competitor having a self-serve tier is not saturation, and the price was never
  confirmed.
- **Corrected-F5 question**: verify Red Points' actual self-serve price and what it includes. If it is
  enterprise-priced with a token self-serve tier, the SMB gap is real.
- **Research tasks**: F7 first (would Amazon/Shopify bundle brand protection? Amazon Brand Registry is free
  and this is a genuine threat — check it before anything else). Then Red Points pricing, then Shopify App
  Store for existing apps.

---

## TIER 2 — Fable explicitly endorsed reviving these

### R5. Silent-drift DIAGNOSIS for scrapers and agents (not auto-repair)
- **Originally killed by**: Kadoa, verbatim and double-verified: "When a workflow breaks, Kadoa detects it
  and fixes the code automatically." Score 2/10.
- **Fable's reasoning for revival**: Kadoa's claim is *auto-repair*. That specific claim should stay dead.
  But **diagnosis and normalization of silent drift across undocumented formats** is a different wedge, and
  it is literally what the founder's `codex-spend` already does (parsing multiple undocumented Codex
  SQLite/JSONL schema variations to produce one consistent read). Diagnosis, not repair.
- **Corrected-F5 question**: would Kadoa's team say "that's us"? For "we fix your broken scraper," yes. For
  "we tell you *why* your output silently changed and what shifted," plausibly no.
- **Hard caveats, do not skip**: Kadoa's confirmed scope is extraction/ETL for financial services, sold
  enterprise with no public pricing, so an SMB/self-serve wedge is genuinely open. BUT the original F1 for
  this direction FAILED (the only quotes were already-fixed library bugs in browser-use/Stagehand, and there
  were zero unprompted HN/Reddit complaints). **F1 must be re-established from scratch or this stays dead.**

### R6. Agentic-commerce readiness audit
- **Originally killed by**: "Asva AI ships the identical free-tool-plus-paid-tier product today, confirmed by
  direct scrape." Score 1/10.
- **Fable's reasoning for revival**: one named competitor in a young category is "not a crowded no."
- **Corrected-F5 question**: Asva AI's free-tool-plus-paid-tier is the same *motion*, so this needs a genuine
  angle, not a reprice.
- **Hard caveat**: F1 was weak. The category may be too new for anyone to have voiced pain yet, which is the
  same trap that killed the crypto ideas ("infrastructure for a market that does not exist").

---

## TIER 3 — F5-only but with a different filter likely to kill them

Listed for completeness. Expect these to die; check the named filter first and stop early.

| Idea | Original F5 kill | The filter that will actually kill it |
|---|---|---|
| Self-correcting document extraction | Reducto, LlamaParse, Unstructured.io funded | F5 genuinely crowded AND the original note said "no vertical access to differentiate" — you need a vertical you can reach. Probably still dead. |
| Verified API ground truth for coding agents | Context7, DeepWiki, Ref.tools, GitMCP | **F2: these are all free.** No budget line. Same disease as every MCP idea. |
| Auto-apply job agent | LazyApply (10,000+ users), Jobright | F2/F7: consumer, low willingness to pay, and platforms actively fight it. |
| Multiplayer sessions for support agents | Decagon, Sierra, Intercom Fin | Best-funded category on the whole list. F5 is *actually* saturated here; a "we don't do that" is implausible. |
| Zoning change alerts | Regrid, Reonomy, Zoneomics | Original kill also said **no confirmed budget line for alerts** — that is an F2 failure, not F5-only. |

## DO NOT REVIVE (Fable was explicit)

- **MCP security scanning** — five named shippers (mcp-scan/Invariant Labs, Agent Shield, protect-mcp,
  mcp-shield, ClawSecure). Saturated.
- **Auto-PR regenerated API clients** — Speakeasy / Stainless / Fern's literal core business.
- **Bot-vs-human / agent verification** — Cloudflare Web Bot Auth and HUMAN Security own the primitive.
  Infrastructure giants owning a primitive is not a crowded market, it is a closed one.
- **Anything MCP-monetized** — the whole ecosystem is free and OSS; F2 has no answer.
- **Agent action gate** — Claude Code PreToolUse hooks plus 8 free OSS clones. Died 1/10 today.

---

## Suggested research plan for the next session

Run these as parallel cheap workers (glm-worker / opencode-worker / haiku), one per candidate, each told to
**answer F7 first and stop early if F7 fails**, and to default to killing the idea.

1. **R1 tenders** — F7: does SAM.gov / EU TED / India GeM / UK Contracts Finder publish free structured
   APIs? Then GovTribe & HigherGov pricing, then the corrected-F5 "would they say that's us" test.
2. **R2 permits** — F7: how many US jurisdictions publish free Socrata/ArcGIS open-data APIs? Then
   Shovels.ai coverage gaps.
3. **R4 brand protection** — F7: what does Amazon Brand Registry give away free? Then verify Red Points'
   actual self-serve price (currently UNVERIFIED).
4. **R5 drift diagnosis** — F1 FIRST, not F7: find linked 2025-26 quotes from people who discovered their
   extraction was silently wrong. If under 4 real quotes, kill it. This is the one where F1, not F7, is the
   gate, because F1 already failed once.
5. **R3 real-asset data** — lowest priority; F4 is likely fatal for a solo unknown.

Every worker prompt must end with: *"Do not spawn subagents; return what you have."*

Reminders that cost time last session: Reddit `.json` endpoints 403 and Firecrawl cannot scrape Reddit — use
`firecrawl search "site:reddit.com <query>"`. The HN Algolia API
(`curl 'https://hn.algolia.com/api/v1/search?query=X&tags=comment'`), `api.github.com/search/issues` and
`registry.npmjs.org` are free and unlimited. Firecrawl: `scrape`=1 credit, `search`=2 and returns content,
JSON/extract mode = **+4 per page** so avoid it. ~741 credits remain of 1,000.
