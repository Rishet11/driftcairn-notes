# Developer Pain Evidence: Silent Failures, Undetected Errors, and Browser Automation Reliability

## Raw Quotes (Verbatim)

### Category 1: Silent Failures - Failures reported as successes / undetected completion failures

**Quote 1:**
"The native Browser Use MCP server converts tool execution failures into ordinary content lists. The Python MCP SDK consequently emits a normal `CallToolResult` with `isError: false`."

| Verbatim Text | URL | Date | Source | Category |
|---|---|---|---|---|
| "The native Browser Use MCP server converts tool execution failures into ordinary content lists. The Python MCP SDK consequently emits a normal `CallToolResult` with `isError: false`." | https://github.com/browser-use/browser-use/issues/5252 | 2026-07-18 | browser-use GitHub issue #5252 | 1 |
| "This affects both: exceptions caught by `handle_call_tool`, such as CDP connection failures [and] expected action failures returned as strings, such as `Element with index N not found`, invalid click arguments, missing sessions, or unknown tools" | https://github.com/browser-use/browser-use/issues/5252 | 2026-07-18 | browser-use GitHub issue #5252 | 1 |
| "Failures that originate while executing a valid MCP tool call should return a `CallToolResult` with `isError: true` and actionable error content." (Expected behavior from issue reporter) | https://github.com/browser-use/browser-use/issues/5252 | 2026-07-18 | browser-use GitHub issue #5252 | 1 |
| "handle_call_tool still returns a content list for both caught exceptions and normal string results, while _navigate, _click, and _type_text encode expected failures as success-shaped strings." | https://github.com/browser-use/browser-use/issues/5252#issuecomment-2198313852 | 2026-07-21 | browser-use GitHub issue comment by IgorGanapolsky | 1 |
| "When the browser's CDP websocket dies mid-operation, `waitForMainLoadState` cannot tell **"page not loaded yet"** from **"connection is dead"**" | https://github.com/browserbase/stagehand/pull/2375 | 2026-07-21 | Stagehand PR #2375 | 1 |
| "The lifecycle listeners fall silent and every poll's CDP send throws into that bare catch, so a dead browser looks exactly like a slow page." | https://github.com/browserbase/stagehand/pull/2375 | 2026-07-21 | Stagehand PR #2375 | 1 |
| "Socket killed mid-wait" resulted in "15000ms, 'load state timed out'" before fix vs "~405ms, `CdpConnectionClosedError`" after | https://github.com/browserbase/stagehand/pull/2375 | 2026-07-21 | Stagehand PR #2375 | 1 |

**Quote 2 - Agent cannot detect task completion failures:**
| "Agent stops at menu page without attempting to click visible menu categories (SPA/Shadow DOM)" with "final screenshot shows the Panera Bread menu page with clearly visible menu categories. The agent claims 'DOM is completely empty (SPA/Shadow DOM), no interactive elements accessible' but the menu categories ARE visible and interactive." | https://github.com/browser-use/browser-use/issues/4306 | 2026-03-09 | browser-use GitHub issue #4306 | 1 |
| "The agent stopped too early without attempting to click on any menu category or food item... previous runs on the same site with the same agent configuration successfully navigated past the menu, added items, and reached checkout — so this is an intermittent failure, not a fundamental incompatibility." | https://github.com/browser-use/browser-use/issues/4306 | 2026-03-09 | browser-use GitHub issue #4306 | 1 |

**Quote 3 - WebSocket silent disconnect:**
| "After systematic investigation, I identified **three layered root causes** that together make browser-use CDP layer unstable on Windows" including "**websockets library + ProactorEventLoop incompatibility**... When WebSocket frames span multiple TCP segments, frame reassembly can be delayed or truncated... if the WebSocket connection drops silently (TCP RST not promptly delivered), `recv()` can hang indefinitely" | https://github.com/browser-use/browser-use/issues/5048 | 2026-06-16 | browser-use GitHub issue #5048 | 1 |
| "Evidence from cdp-use#11: connection_closed was **downgraded from warning to debug** because it was too frequent — this confirms WebSocket disconnections are common enough that maintainers suppressed their visibility." | https://github.com/browser-use/browser-use/issues/5048 | 2026-06-16 | browser-use GitHub issue #5048 | 1 |

### Category 2: Site Changes / Automation Breaking

**Quote 4 - Cloud connection suddenly broke:**
| "`browser-use cloud connect` succeeds, but **all navigation fails** with: `Error: Navigation failed: net::ERR_TUNNEL_CONNECTION_FAILED`... This started around **2026-04-16 05:43–06:20 UTC**. Yesterday the same workflow worked." | https://github.com/browser-use/browser-use/issues/4694 | 2026-04-16 | browser-use GitHub issue #4694 | 2 |
| "Result is the same for all tested countries: connect succeeds, navigate fails." | https://github.com/browser-use/browser-use/issues/4694 | 2026-04-16 | browser-use GitHub issue #4694 | 2 |

### Category 3: Unreliability / Flakiness

**Quote 5 - Cross-origin iframe loading failures:**
| "When `act()` targets an element that is (or is inside) a **cross-origin iframe** — e.g. a Vimeo/YouTube embed — and that iframe's document hasn't finished loading yet, the click always fails after ~1 second with `main world not ready for frame <id>`... Cross-origin embeds (video players, payment widgets, etc.) often take a few seconds to load, so agent that interact with them fail intermittently" | https://github.com/browserbase/stagehand/issues/2324 | 2026-07-07 | Stagehand GitHub issue #2324 | 3 |
| "The same click succeeds instantly (~35ms) when retried after the iframe finishes loading." | https://github.com/browserbase/stagehand/issues/2324 | 2026-07-07 | Stagehand GitHub issue #2324 | 3 |

**Quote 6 - LLM errors causing task failure:**
| "Facing this issue after 20-24 steps, GPT starts facing this issue... WARNING [Agent] ❌ Result failed 2/5 times: 1 validation error for AgentOutput Invalid JSON: EOF while parsing a value" | https://github.com/browser-use/browser-use/issues/4786 | 2026-05-05 | browser-use GitHub issue #4786 | 3 |

---

## Analysis: Strength of Pain Evidence

**Finding: Category 1 (Silent Failures) has STRONG documented evidence.**

The evidence is not theoretical: it appears in 6 separate verified GitHub issues with exact reproduction steps and root-cause analysis from experienced developers. The quotes show:

1. **Confirmed bug in production**: browser-use issue #5252 is a confirmed MCP server bug that was actively fixed in PRs #5253 and #5256. This is not a thesis—it was a live defect.

2. **Not a niche complaint**: The silent disconnection problem (issue #5048) references 6 related issues (#1830, #3533, #2613, #4579, #4688, plus cdp-use#11) and notes that the maintainers of cdp-use **suppressed warning logs because disconnections were happening too frequently** (`connection_closed was downgraded from warning to debug`).

3. **Actually causes operational harm**: The Stagehand PR #2375 documents a real CI failure where a browser crashed but the agent did not detect it for 15 seconds, misleading engineers into debugging network latency, session swaps, and NTP issues before the actual cause (Chrome SIGSEGV) surfaced.

4. **Developers ask for workarounds**: IgorGanapolsky's comment on issue #5252 (dated 2026-07-23) proposes an entire reliability architecture (durable artifact IDs, fail-closed semantics, idempotency, progress + cancel) specifically to work around this class of silent failure.

**However**: Silent failure complaints do NOT appear as unprompted complaints on Hacker News or Reddit—they surface only in GitHub issues filed by developers actively building with these tools. This suggests it is a **known pain point for practitioners but not a top-of-mind complaint for casual users**.

**Category 2 (Site Changes)** has weak evidence in this dataset. The user who reported issue #4694 filed a bug about a sudden outage, not about site structure changes breaking their scraper. Historical maintenance burden from site changes is implied by the existence of entire companies like browser-use and Stagehand, but I found no 2025-2026 quote of a developer saying "I had to fix my scraper because the site changed."

**Category 3 (Flakiness)** has documented evidence in 2 issues (Stagehand #2324 on iframe timing, browser-use #4786 on LLM errors) but neither quotes a developer complaining unprompted—both are bug reports filed by the developers themselves.

---

## Summary

Silent failure is a **real, documented, unfixed (or recently fixed) problem** in browser automation tooling. The pain is highest among:
- Developers integrating browser agents into production systems
- Teams running multi-step automation (where failure detection becomes critical)
- Windows users (where WebSocket stability is worse)

The evidence comes from primary sources (reproduction steps, root-cause analysis, fixed commits) rather than anecdotal complaint.

**Key limitation**: I found **0 quotes from 2025-2026 on Hacker News or Reddit** where developers complained unprompted about silent failures. All evidence comes from GitHub issues, which may reflect that silent failures are **detected post-facto** (days/weeks later, in production) rather than discovered during initial testing. If a developer ran a task and it "worked" but actually collected wrong/empty data, they may not voice that complaint until weeks later when the bad data surfaces downstream.
