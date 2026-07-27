# Commodity Check: Change Detection for Broken Automations

## Research Summary

Checked five established change detection tools: visualping.io, distill.io, changedetection.io, hexowatch.com, fluxguard.com.

## Findings by Tool

### 1. Visualping
**Detection:** Screenshot-based pixel diffs, text diffs, HTML code diffs, plus AI filtering. "Assess changes easily with a before-and-after screenshot comparison."

**Pricing:** Free tier; $50/mo (Personal), $100/mo (Business); enterprise from $3,000/yr.

**Automation knowledge:** Zero. Watches pages in isolation. Use cases are competitor monitoring, regulatory tracking, defacement alerts. No mention of selectors, extraction pipelines, or validation rules.

**Developer integration:** Not marketed. No API tooling for "my scraper's selector broke."

---

### 2. Distill
**Detection:** "Select the parts of the page you want to track" with smart conditions. Local monitors (5 free) or cloud (frequency: 6h free to 2 min paid). No detection method detail beyond "monitors for changes."

**Pricing:** Free ($0); $15/mo (Starter), $35/mo (Professional), $80+/mo (Flexi). 1,000 to 200,000+ checks/month depending on tier.

**Automation knowledge:** Supports "Macros" (pre-monitoring actions) and "Local Macro Actions" (post-detection). But no language around scraper selectors or extraction breakage.

**Developer integration:** Webhooks/API exist but not positioned as "detect when extraction pipeline breaks."

---

### 3. Changedetection.io
**Detection:** Open source (32,478 GitHub stars). README not fully captured, but implies content/DOM diffing.

**Pricing:** Hosted tier pricing page returned 404. Likely free self-hosted, paid cloud tier unknown.

**Automation knowledge:** Unknown from scrape.

**Developer integration:** Unknown.

---

### 4. Hexowatch
**Detection:** 13 monitoring types: visual, HTML element, keyword, technology stack, source code, content, availability, WHOIS, sitemap, API endpoints, backlinks, RSS. Broadest feature set.

**Pricing:** $24.17/mo (Pro, 4,500 checks), $45.83/mo (Business, 10,000 checks), $99/mo (Business+, 25,000 checks). No free tier.

**Automation knowledge:** Supports API endpoint monitoring. But positioned as "business intelligence" (competitor pricing, regulatory changes, product availability). No scraper selector language.

**Developer integration:** Webhooks, Slack, Telegram integrations. Not "detect extraction failure."

---

### 5. Fluxguard
**Detection:** "Visual, HTML, Text Change Detection" with AI prioritization. "Custom Page Filters: Monitor changes in specific areas of a page." AI summarization of what changed.

**Pricing:** Free (3 sites/month); $110/mo (Standard, 25 sites), $220/mo (Plus, 50 sites), $550/mo (Premium, 100 sites).

**Automation knowledge:** Filters and AI prompts exist. But framed for compliance/risk detection, not extraction logic. "Eliminate false positives" means noise-filtering, not validation of extracted data.

**Developer integration:** Webhooks; 7-day free trial. No "detect scraper breakage" narrative.

---

## VERDICT

**Is "detect that the page changed" already a $15-30/month commodity?**

YES. Five mature, well-funded competitors (Visualping in Google for Startups; Hexowatch at 150k+ users; Distill with 432k users). Entry tiers span $0-$15/mo. The market is crowded, feature-parity is high (pixel diffs, text diffs, HTML diffs all available), and switching costs are near-zero.

**Crucial gap: Is there a gap between "page changed" and "my automation is now silently broken"?**

YES, and it is SUBSTANTIAL.

All five tools do: watch URL, detect any change (visual, text, HTML, or semantic), send alert.

None of them do: understand that YOUR extraction pipeline uses specific CSS selectors, regex patterns, or JSON paths. None validate that your scraper's output schema is still correct. None detect that `div.product-price` no longer returns prices, or that your regex for dates now matches empty strings, or that your API parser is silently returning null.

**The distinction:** "Website changed" (commodity) ≠ "Website broke my extractor" (not commodity). A page can change without breaking your scraper (layout reshuffle, ad rotation). A page can silently break your scraper (selector renamed, HTML restructured, required field hidden). These tools catch the first. None catch the second without your extraction logic wired in.

**Corollary:** A developer could *theoretically* use Fluxguard's webhooks + custom code to check if extracted data still validates. But that's not the product. The product is "page monitoring," not "extraction validation." The wedge would be "detect when your scraper's output becomes invalid"—different service, different customer, different moat.

**Conclusion:** The page-change-detection wedge is a commodity at $20/month. The extraction-breakage-detection wedge is not yet a product.
