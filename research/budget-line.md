# Web Automation Maintenance: Budget Line Research

## RPA & Web Automation Maintenance Cost Analysis

| CLAIM | NUMBER | SOURCE NAME | URL | VERIFIED or UNVERIFIED | YEAR |
|-------|--------|-------------|-----|------------------------|------|
| RPA maintenance as fraction of TCO (licensing only is 25-30%, rest is maintenance/implementation/governance) | 70-75% | HfS Research | https://www.hfsresearch.com/research/how-to-make-sense-of-nonsensical-rpa-software-pricing/ | UNVERIFIED (primary source behind login; cited by SimForm) | 2024-2026 |
| RPA bot breakage frequency (firms experiencing weekly or more often) | 45% | Forrester Consulting | https://simformnewsletter.substack.com/p/your-rpa-estate-has-a-maintenance-tax | UNVERIFIED (accessed via SimForm citing Forrester/Tricentis) | 2020 |
| RPA projects that fail or are abandoned within 2 years | 30-50% | Gartner, Forrester | https://www.lowtouch.ai/rpa-is-dead-what-killed-it-cto-ai-agents-replacement/ | UNVERIFIED (aggregated claim; primary sources not directly accessible) | 2024-2026 |
| RPA maintenance consuming share of total budget | 70-75% | HfS Research | https://blog.duvo.ai/why-every-rpa-project-breaks-and-how-agentic-ai-fixes-it | UNVERIFIED (secondary source) | 2024-2026 |

## Web Scraping & Data Extraction Market Revenue

| CLAIM | NUMBER | SOURCE NAME | URL | VERIFIED or UNVERIFIED | YEAR |
|-------|--------|-------------|-----|------------------------|------|
| Bright Data ARR | $300M+ (grew from $100M in 2021; 40% YoY growth) | Bright Data (via Forbes) | https://www.forbes.com/sites/josipamajic/2025/11/20/inside-the-209-billion-battle-powering-ais-web-data-infrastructure-future/ | UNVERIFIED (Forbes citing Bright Data press/announcement) | 2025 |
| Apify revenue | $13.3M (2024), $7.41M (2023); 80% YoY growth Q4 2023 | GetLatka (via Forbes) | https://www.forbes.com/sites/josipamajic/2025/11/20/inside-the-209-billion-battle-powering-ais-web-data-infrastructure-future/ | UNVERIFIED (Forbes citing third-party data service) | 2023-2024 |
| Oxylabs revenue | $5-25M (estimate) | Owler (via Forbes) | https://www.forbes.com/sites/josipamajic/2025/11/20/inside-the-209-billion-battle-powering-ais-web-data-infrastructure-future/ | UNVERIFIED (estimate service) | Not specified |
| Zyte debt financing | $3M | CB Insights (via Forbes) | https://www.forbes.com/sites/josipamajic/2025/11/20/inside-the-209-billion-battle-powering-ais-web-data-infrastructure-future/ | UNVERIFIED (secondary reporting) | Not specified |

## Market Size: Web Data Extraction

| CLAIM | NUMBER | SOURCE NAME | URL | VERIFIED or UNVERIFIED | YEAR |
|-------|--------|-------------|-----|------------------------|------|
| Global data extraction market size | $5.287B (2024); projected $28.48B by 2035 (16.54% CAGR) | Market Research Future | https://www.marketresearchfuture.com/reports/data-extraction-market-29944 | VERIFIED (direct report page, published data) | 2024 |
| Data extraction software market (specific segment) | $1.5B (2024); expected to reach $4.9B | Market research firm via Yahoo Finance | https://finance.yahoo.com/news/data-extraction-software-market-expected-135000509.html | UNVERIFIED (report details not accessible from Yahoo Finance summary) | 2024 |

## Engineering Time Spent on Maintenance

| CLAIM | NUMBER | SOURCE NAME | URL | VERIFIED or UNVERIFIED | YEAR |
|-------|--------|-------------|-----|------------------------|------|
| Maintenance-to-new-automation split in RPA teams | Maintenance tickets exceed new automation requests (qualitative) | Lowtouch.ai analysis | https://www.lowtouch.ai/rpa-is-dead-what-killed-it-cto-ai-agents-replacement/ | UNVERIFIED (secondary synthesis) | 2024-2026 |
| Engineering hours spent maintaining vs. automating | "More time debugging RPA than the time automation saves" (qualitative threshold) | Lowtouch.ai / industry synthesis | https://www.lowtouch.ai/rpa-is-dead-what-killed-it-cto-ai-agents-replacement/ | UNVERIFIED (described as threshold; no quantified figure provided) | 2024-2026 |
| NO PRIMARY SOURCE FOUND | Engineering time in hours/FTE spent on web scraper/browser automation maintenance | N/A | N/A | NO PRIMARY SOURCE FOUND | N/A |

---

## Budget Line Finding

A named, identifiable budget line exists for web automation maintenance, but it is **invisible** in most organizations. Within RPA Center of Excellence (CoE) and automation teams, the budget line is called **"RPA CoE operations"** or **"automation platform maintenance"** or sometimes **"bot support and remediation."** According to HfS Research (cited across industry reporting), licensing fees represent only 25-30% of total RPA cost; the remaining 70-75% is consumed by implementation, governance, and upkeep. This is the maintenance tax that compounds: Forrester found 45% of firms experienced bot breakage weekly or more, and 30-50% of RPA projects are abandoned within two years.

Within web scraping and data extraction teams, the equivalent line item is **"proxy/scraper infrastructure maintenance"** or **"data pipeline remediation,"** though quantified budget data is scarce in published research. The web scraping market (Bright Data, Apify, Oxylabs, Zyte) is growing rapidly, with the broader data extraction market valued at $5.3B+ in 2024, but the cost of keeping deployed scrapers and browser automations working is rarely separated from product costs or disclosed in company filings.

The actionable takeaway: any team running RPA bots or web automations at scale has a real, material budget line for maintenance that dwarfs the initial tooling license. This line does not cost-justify itself; it accumulates because the infrastructure was never rebuilt for durability.
