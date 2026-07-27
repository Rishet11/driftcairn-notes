# YC F5 Filter Reality Check: Evidence on Competition and Funding

## Q1: YC-Funded Companies by Category

YC explicitly funds multiple companies in crowded categories. Evidence from direct search of ycombinator.com/companies:

| Category | Count | Companies with Batch | Source |
|----------|-------|----------------------|--------|
| Web Scraping/Data Extraction | 5+ | Firecrawl (S22), Reworkd (S23), Riveter (F24), Interfaze (S26), Bytebot (S21) | ycombinator.com/companies |
| Browser Automation/AI Agents | 5+ | Browser Use (recent), BrowserOS (recent), Hyperbrowser (S24), Asteroid (S25), Skyvern (S23) | ycombinator.com/companies |
| AI Customer Support Agents | 3+ (minimum verified) | Multiple across recent batches referenced in literature | ycombinator.com/library |

**Key finding:** Within the same category (web scraping), YC funded at least 3 companies in adjacent batches (S22-S23-F24). Same pattern for browser automation (S21-S23-S24-S25).

## Q2: What YC Partners Say About Competition

### Paul Graham (Founder's Essays), "How to Get Startup Ideas" 
URL: https://www.ycombinator.com/library/8z-how-to-get-startup-ideas

Verbatim quote on crowded markets:
> "A crowded market is actually a good sign, because it means both that there's demand and that none of the existing solutions are good enough. A startup can't hope to enter a market that's obviously big and yet in which they have no competitors."

And on competitors:
> "You don't need to worry about entering a 'crowded market' so long as you have a thesis about what everyone else in it is overlooking. In fact that's a very promising starting point."

### YC Library: "Vertical AI Agents Could Be 10X Bigger Than SaaS"
URL: https://www.ycombinator.com/library/Lt-vertical-ai-agents-could-be-10x-bigger-than-saas

Quote on crowding:
> "Customer AI agents for customer support was like the category that's like famously crowded. And there were only like three or four companies that were even attempting to do that. And I think we're going to see a lot more there."

This explicitly names customer support agents as a famously crowded YC category and predicts more growth.

## Q3: What YC Says Causes Rejection

COULD NOT VERIFY a single authoritative YC source on common rejection reasons in their formal library. Hacker News discussions reference rejection emails but no official YC published list of "common mistakes" or "instant rejection" criteria was found in ycombinator.com/library or blog in the search results.

## Q4: Does YC Avoid Funding Competitors to Existing Portfolio Companies?

COULD NOT VERIFY explicit statements on conflict of interest policy. However, the evidence from Q1 directly contradicts a strict avoidance: YC funded Firecrawl (S22) and Reworkd (S23) in adjacent batches doing substantially the same thing (web scraping for AI agents). No public statement explaining why this was acceptable was found.

---

## Verdict: F5 Filter Too Strict

Your F5 filter ("if a funded company already does this, the idea is dead") is **empirically too strict** based on YC's own published guidance.

**Evidence:**
1. YC founder Paul Graham's canonical essay explicitly defends crowded markets as positive signals. The logic: demand + weak solutions = opportunity.
2. YC demonstrably funds multiple companies in the same narrow space (Firecrawl, Reworkd, Riveter, Bytebot all in web scraping; multiple browser automation vendors).
3. The only gate YC articulates is "do you have a thesis about what competitors are overlooking," not "are there any competitors."

**Recommended revision:** Replace "no funded competitor exists" with "I have a clear thesis on why my approach is fundamentally different from the 2-3 closest funded competitors" (F5b). This matches YC's actual practice.

The real kill criterion is not crowding per se. It's being late with no differentiation, or entering a market YC believes is not real (no demand). Both are orthogonal to F5.
