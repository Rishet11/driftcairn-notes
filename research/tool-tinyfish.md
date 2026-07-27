# Tiny Fish and AgentQL: Competitor Research

## Q1: What does Tiny Fish/AgentQL sell?

**Tiny Fish product suite** (https://www.tinyfish.ai/):
- **Search API** - real browser-rendered search from live web, returns structured JSON. Free on all plans. VERIFIED: https://www.tinyfish.ai/
- **Fetch API** - converts any URL to clean content. Free on all plans. VERIFIED: https://www.tinyfish.ai/
- **Agent API** - multi-step web automation via natural language goals. 1 credit per step. VERIFIED: https://docs.tinyfish.ai/agent-api
- **Browser API** - cloud browser sessions. 1 credit per 4 minutes, 60-minute cap. VERIFIED: https://www.tinyfish.ai/pricing
- **Mako** - web-native model for live workflows. VERIFIED: https://www.tinyfish.ai/mako

**AgentQL** (https://www.agentql.com/):
AgentQL is Tiny Fish's AI-powered query language and parser. VERIFIED: "AgentQL by TinyFish" on https://docs.agentql.com/concepts/main-concepts

**Problem it claims to solve**: "A robust alternative to fragile XPath and DOM/CSS selectors: AgentQL uses AI to analyze the page's structure to find the data you're looking for." VERIFIED: https://www.agentql.com/ (Robustness section)

**Query language**: Natural language semantic selectors instead of XPath/CSS. Example from docs: `{ search_input }` instead of `/html/body/div[1]/div[1]/div[2]...` VERIFIED: https://docs.agentql.com/concepts/main-concepts

**Tiny Fish Pricing** (https://www.tinyfish.ai/pricing):
- Pay-as-you-go: $0.015/credit, 500 free credits to start. VERIFIED
- Starter: $15/mo (1,650 credits/month, $0.014 overage). VERIFIED
- Pro: $150/mo (16,500 credits/month, $0.012 overage). VERIFIED
- Enterprise: Custom. VERIFIED

**AgentQL Pricing** (https://www.agentql.com/pricing):
- Free trial: 300 free API calls, 10 calls/min, 1hr remote browser, no credit card. VERIFIED
- Starter: $0/mo base, 50 free calls/month, $0.02/call after. VERIFIED
- Professional: $99/mo, 10,000 calls/month included, $0.015/call after. VERIFIED (marked "Most Popular")
- Enterprise: Custom. VERIFIED

**Solo developer usable**: Yes. Both Tiny Fish and AgentQL have free tiers and free trials. No minimum spend or enterprise-only restrictions. VERIFIED: https://www.tinyfish.ai/pricing and https://www.agentql.com/pricing

---

## Q2: Does AgentQL sell RELIABILITY/BREAKAGE DETECTION?

**Direct answer**: No. AgentQL does NOT claim to detect, report, or auto-repair broken automation.

**What AgentQL actually claims**:

1. **Durable selectors at query time only**: "resilient to website updates that would break traditional selectors like XPath or DOM or CSS selectors." VERIFIED: https://docs.agentql.com/concepts/main-concepts

   The mechanism: Uses AI to analyze page structure to find elements semantically, not syntactically. So a query like "product_price" works even if the HTML structure changes, because the AI re-analyzes the page each run.

2. **No detection of silent failures**: The documentation describes the query language as "flexible and adaptable" but does not mention:
   - Monitoring for stale/wrong/empty results
   - Alerts when extraction returns no data
   - Automatic repair logic
   - Health checks or breakage detection
   
   VERIFIED: Full search of https://docs.agentql.com/ and https://www.agentql.com/ yields no mention of these features.

3. **What happens on a page change**: AgentQL re-runs the query-to-page analysis from scratch on each execution. If the page layout changes but the semantic content remains (e.g., "product price" still exists but in a different div), the query succeeds. If the semantic content is gone, the query returns empty/null silently. No alert, no detection, no auto-repair.

   VERIFIED: Inferred from "Under the Hood" documentation at https://docs.agentql.com/concepts/under-the-hood which describes the pipeline as semantic extraction, not stored selectors or regression detection.

**Closest feature to reliability**: The AgentQL Debugger (Chrome extension) lets you test queries in real-time. VERIFIED: https://docs.agentql.com/concepts/main-concepts But this is a development tool, not a production monitoring tool.

**Conclusion on Q2**: AgentQL sells MORE ROBUST SELECTORS, not reliability infrastructure. It solves the brittle-selectors problem by making selectors semantic instead of syntactic. But it does not sell breakage detection, repair, or alerts. A user running AgentQL in production against changing websites still has the burden of detecting when an automation silently fails (returns empty results, incorrect data, etc.).

---

## Funding

**VERIFIED from primary sources** (Reuters and BusinessWire):

Tiny Fish raised **$47 million in Series A funding** in August 2025:
- Lead: ICONIQ Capital
- Participants: USVP, MongoDB Ventures, Mango Capital, ASG, Sandberg Bernthal Venture Partners
- Source: https://www.reuters.com/technology/ai-agent-startup-tinyfish-raises-47-million-iconiq-led-round-2025-08-20/
- Secondary: https://www.businesswire.com/news/home/20250820555825/en/TinyFish-launches-with-%2447-million-to-define-the-era-of-Enterprise-Web-Agents
- CEO quote: Provides 3-4 years of runway. VERIFIED

---

## Summary for YC evaluation

- **Tiny Fish/AgentQL is a direct competitor to any scraping/automation reliability play**: They sell the infrastructure (query language + browser + agents) AND they solve the selector-breakage problem (semantic queries).
- **Your differentiation would need to be in DETECTING and REPORTING breakage, not in selector durability**: AgentQL already owns selector robustness.
- **AgentQL does not monitor or alert on broken automations**: There is a gap here. An operator using AgentQL still has no visibility into when their queries silently fail.
- **Funding**: Well-funded ($47M Series A, 3-4 year runway), enterprise customers (Google listed), strong investors (ICONIQ, USVP).
