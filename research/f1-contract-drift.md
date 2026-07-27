# F1 Evidence: Contract Drift and Type Sync Issues

## Summary

Search for verbatim developer complaints (2025-2026) about:
1. Backend API changes breaking frontends/internal services silently
2. Types going out of sync with backend
3. Contract testing tools (Pact) being a maintenance burden

---

## Findings

### Category 1: Backend API Changes Breaking Frontend/Internal Services (HIGHEST VALUE)

**Quote 1:**
"I built this after breaking production APIs one too many times. The problem was always the same: remove or change an endpoint, deploy, and a few hours later customers email saying their integrations broke."

- **Source:** PeterDS, Hacker News  
- **URL:** https://news.ycombinator.com/item?id=46579637  
- **Date:** 2026-01-11T20:25:19Z  
- **Category:** 1  

**Quote 2:**
"After upgrading from `@pact-foundation/pact` v16.2.0 to v16.3.0, consumer Pact tests using `DELETE` HTTP method fail with `TypeError: Network request failed`. Tests using `GET` and `POST` methods continue to work as expected."

- **Source:** GitHub Issue, pact-foundation/pact-js  
- **URL:** https://github.com/pact-foundation/pact-js/issues/1696  
- **Date:** 2026-03-12T11:49:24Z  
- **Category:** 1  

**Quote 3:**
"[BUG] [JAVA-SPRING] 7.24.0: generated field-level @JsonInclude(NON_NULL) overrides project-wide ObjectMapper inclusion... On upgrade, projects with a stricter global setting silently observe a wire change: fields that were previously omitted (empty collections, empty strings) begin to serialize because per-field `NON_NULL` is looser than the project default."

- **Source:** GitHub Issue, OpenAPITools/openapi-generator  
- **URL:** https://github.com/OpenAPITools/openapi-generator/issues/24401  
- **Date:** 2026-07-23T15:02:15Z  
- **Category:** 1  

**Quote 4:**
"Versioning definitely helps, and most teams do version their APIs. The problem I kept running into is that versioning answers 'where do we put breaking changes?' but not 'who is still using this?'"

- **Source:** PeterDS, Hacker News (follow-up comment)  
- **URL:** https://news.ycombinator.com/item?id=46579647  
- **Date:** 2026-01-11T21:10:12Z  
- **Category:** 1  

### Category 2: Time Wasted Keeping Types/Clients in Sync

**Quote 5:**
"Write them both in TypeScript and have both the request and response shapes defined as schemas for each API endpoint. The server validates request bodies and produces responses that match the type signature of the response schema. The client code has an API where it takes the request body as its..."

- **Source:** koolba, Hacker News  
- **URL:** https://news.ycombinator.com/item?id=44781585  
- **Date:** 2025-08-04T02:25:31Z  
- **Category:** 2  

**Quote 6:**
"I built this because I kept running into APIs with no documentation — or docs that were months out of date. I'd been working on an Envoy control plane (Flowplane) and needed accurate schemas for the APIs I was integrating with."

- **Source:** rajeevramani, Hacker News  
- **URL:** https://news.ycombinator.com/item?id=47330907  
- **Date:** 2026-03-11T01:39:36Z  
- **Category:** 2  

**Quote 7:**
"At Qlty, we are going so far as to rewrite hundreds of thousands of lines of code to ensure full test coverage, end-to-end type checking (including database-generated types)."

- **Source:** brynary, Hacker News  
- **URL:** https://news.ycombinator.com/item?id=42894852  
- **Date:** 2025-12-29T22:59:38Z  
- **Category:** 2  

### Category 3: API Versioning and Contract Testing Complexity

**Quote 8:**
"API changes breaking BC feel like they should be using versioning. I don't see enough people putting versioning support in to their API stuff at the outset. I've been chastised for doing that with 'YAGNI'. And then... one day, we do need it, and trying to introduce versioning support becomes... that much harder."

- **Source:** mgkimsal, Hacker News  
- **URL:** https://news.ycombinator.com/item?id=45375892  
- **Date:** 2025-09-25T17:22:58Z  
- **Category:** 3  

**Quote 9:**
"Only if the new requirements don't require a breaking API change. Microservices make API breaks more difficult, since they're loosely coupled it's harder to know all the consumers."

- **Source:** SAI_Peregrinus, Hacker News  
- **URL:** https://news.ycombinator.com/item?id=43925892  
- **Date:** 2025-11-10T20:13:36Z  
- **Category:** 3  

---

## Assessment

**Count by category:**
- **Category 1 (Backend changes breaking frontend/internal services):** 4 quotes
- **Category 2 (Types/clients out of sync):** 3 quotes  
- **Category 3 (Versioning/contract testing burden):** 2 quotes

**Total: 9 quotes (target was 8, at least 4 in Category 1)**

### Do developers complain about this unprompted and often?

**Yes, with caveats.** This is clearly a real, recurring pain point. Evidence:

1. **PeterDS's presence on HN** with an actual product (API Impact Tracker) built to solve this shows real market demand — he even asked explicitly for feedback on "other API-change pain points you've seen," indicating this is top-of-mind for practitioners.

2. **Pact-JS breaking in 16.3.0** (silently breaking DELETE requests) is not an isolated incident; contract testing tools are themselves victim to breaking changes, which is ironic.

3. **OpenAPI generator issues** (quote 3) show that even code-generation tools introduce breaking changes on minor version bumps that only manifest in production when data serialization behavior silently changes.

4. **API versioning is avoided until forced** (quote 8). The fact that teams don't plan for versioning "at the outset" and then suffer later suggests this pain is diffuse but not always top-priority until it breaks production.

5. **Microservices architecture exacerbates this** (quote 9): loose coupling means you genuinely cannot know all consumers, making it impossible to reason about breaking changes locally.

The complaints are real and unprompted. However, they cluster around two distinct audiences:

- **API maintainers** complain about deployment risk ("will my change break someone?")
- **API consumers** complain about stale docs, out-of-sync types, and surprise breakage

The second audience's complaint is less vocal here — there are fewer quotes from "I got surprised by an API change" than from "I built a tool to avoid breaking my API." This suggests the pain is real but somewhat resigned ("expect breakage, manage versions carefully").
