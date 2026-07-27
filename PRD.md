# PRD.md — MOLT (working name)

Consumer-side API breaking-change remediation, narrowed to AI/LLM SDK churn. When an AI provider ships a
breaking SDK or API change, detect it against the user's actual codebase and generate the migration.
Delivered as a local CLI and a GitHub Action running in the customer's own CI.

---

## 1. Problem statement

AI provider SDKs break on a schedule nobody controls, and the consumer eats the cost every time. Stripe
shipped two major breaking versions of stripe-node in one week; OpenAI has killed entire model families
with API-level cutoffs; libraries ship breaking changes with no migration guide at all. The pain is not
theoretical, it is a recurring tax paid in engineering hours by anyone who calls a third-party AI API.

> "Releasing two MAJOR SDK versions with breaking changes in a single week doesn't help either. I dread
> every time they release a new SDK version because for me it means only more work for zero value. I've
> got so incredibly tired of their constant flow of 'innovation' in the API and SDK that I have finally
> gave up and created another SDK for Stripe from scratch."
> — HN user egorfine, 2026-04-20 (news.ycombinator.com/item?id=47830575)

> "When they make a change that breaks the existing API contract it always makes for several miserable
> days for me."
> — HN user freedomben, on Cloudflare, 2025-07-16 (news.ycombinator.com/item?id=44578490)

> "The Batch Export API appears to have introduced a breaking change to the destination.type enum...
> Without any changes on our side, requests started failing with the following error: invalid_input:
> The 'S3' destination type is deprecated and can no longer be created."
> — PostHog GitHub issue #65834, 2026-06-24

> "OpenAI just announced they're killing GPT-3 and other older models... If you have other models baked
> into your codebase, you're looking at a massive migration."
> — HN user blagie, 2024-02-22 (news.ycombinator.com/item?id=39456140)

> "We were building a 3D wing shape-optimisation pipeline and ran into API changes with no migration
> guide. The Mesh constructor changed from accepting a meshio.Mesh object to requiring raw numpy arrays...
> it's unclear how to bridge the gap."
> — jax-fem GitHub issue #88, 2026-05-14

> "This deprecation and breaking stuff hell is a result of millions of micro-choices. Thousands of
> person-hours are spent daily."
> — HN user divan, 2025-03-20 (news.ycombinator.com/item?id=43422162)

---

## 2. The user

An engineer at a small AI startup or indie SaaS with OpenAI, Anthropic, or Google Gemini SDK calls
scattered across their codebase. No dedicated platform team. No budget for a "third-party API
governance" tool. They ship features, not SDK-migration babysitting.

The moment: they run `pip install -U openai` or their Dependabot PR merges, and CI goes red with an
error like `AttributeError: module 'openai' has no attribute 'ChatCompletion'`. They now have a choice:
pin the old version and defer the pain, or spend an afternoon (sometimes a full day, per the F1 quotes)
grepping the codebase for every call site, reading a changelog or migration guide if one exists, and
hand-rewriting each one. This tool collapses that afternoon into a command.

---

## 3. The core mechanism, in detail

Three subsystems: the corpus (what changed), the matcher (where it affects you), the migrator (how to
fix it). Detection alone is Group 1 competitors (oasdiff, Bump.sh). Remediation alone, for
first-party code, is Group 2 (OpenRewrite, Codemod.com). The join, aimed at third-party AI SDKs
specifically, is the gap nobody fills (see BRIEF.md F5).

### 3.1 The corpus

A store of "what changed in provider X, when, and how to migrate," keyed by provider, SDK version (or
API version string), and semantic change type (field renamed, method moved, client instantiation
pattern changed, error class relocated, parameter removed).

**How it's built, in order of mechanical-ness:**

1. **OpenAPI spec snapshots and diffs** (fully mechanical). Where a provider publishes an OpenAPI spec
   (Stripe does; OpenAI's is unofficial/community-maintained), snapshot on a schedule and run an
   oasdiff-style diff. This yields structural changes: removed fields, renamed parameters, changed
   response shapes. Store as structured JSON, not prose.
2. **Deprecation and Sunset HTTP headers** (fully mechanical). Per RFC 8594, providers may return a
   `Deprecation` header (date deprecation took effect) and a `Sunset` header (date the endpoint stops
   working), plus a `Link` header pointing to a successor. Where present, this is a machine-readable,
   dated, high-confidence signal, and it is the cleanest possible corpus entry. Poll known endpoints
   periodically and record header presence and values.
3. **Git history mining of official SDKs** (semi-mechanical). Clone stripe-node, openai-python,
   openai-node, anthropic-sdk-python, google-genai, and diff tagged releases for breaking changes: look
   at CHANGELOG.md entries tagged "BREAKING", major version bumps per semver, and diff the public
   surface (exported symbols, class names, method signatures) between tags using the SDK's own
   language's AST tools. This tells you *that* something broke and roughly *where* in the SDK, but not
   automatically the calling-code transformation.
4. **Changelog and release-note scraping** (needs LLM-assisted authoring). Provider blogs and changelog
   pages describe changes in prose ("the ChatCompletion endpoint is now `client.chat.completions`").
   Scrape these (Firecrawl, not custom scrapers, for the corpus-build phase itself since this is a
   one-time/low-frequency job, not the founder's own product surface), then use an LLM to extract a
   structured `{old_pattern, new_pattern, change_type, confidence}` record. Every LLM-authored entry is
   flagged `needs_review` and a human (the founder, pre-launch) confirms it against the actual diff
   before it ships in the corpus.

**Honest callout:** this is a maintenance-effort moat, not a network effect. There is no data here that
compounds because more users touch it; it compounds only because someone keeps doing the tedious work of
tracking providers and authoring correct migration rules. A funded competitor, or Postman (owner of Akita
and the API Network), could redo the top 20 providers in weeks (BRIEF.md F7). What holds up: the
semantics of each provider's changes are not GitHub's or Copilot's to trivially know, and the corpus gets
more valuable per provider added, not per user added.

### 3.2 The matcher

Given a user's codebase, find the call sites actually affected by a given corpus entry. AST-based,
using tree-sitter (language-agnostic grammar, works for Python/JS/TS without a full compiler toolchain)
or a language-native parser (Python's own `ast` module for the v0 CLI, since the launch demo is Python).
Not regex: regex cannot distinguish `openai.ChatCompletion.create(...)` called on the module object from
a local variable named `openai` that happens to share the string, and cannot handle renamed imports
(`import openai as ai`) or multi-line calls.

**Mapping a semantic change to real call sites:**
- *Field renamed* (e.g. `engine=` to `model=` in a call): matcher walks the AST for `Call` nodes whose
  function reference resolves (via import-alias tracking) to the provider SDK, checks keyword argument
  names against the corpus entry's `old_pattern`.
- *Client instantiation pattern changed* (e.g. global `openai.api_key = "..."` to `OpenAI(api_key="...")`
  client object): matcher looks for the specific attribute-assignment shape at module or function scope,
  distinct from a call expression.
- *Error class moved* (e.g. `openai.error.RateLimitError` to `openai.RateLimitError`): matcher scans
  `except` clause exception types and `isinstance` checks, not just call sites, since these are usually
  missed by naive text search.

**Confidence reporting.** Each match is tagged high/medium/low:
- High: exact AST shape match, unambiguous import resolution to the known SDK.
- Medium: shape match but import resolution is ambiguous (e.g. dynamic import, wildcard import, or a
  wrapper function that re-exports the SDK call).
- Low: pattern found via a broader heuristic (e.g. string literal matching a deprecated model name
  inside a variable, not a direct call) and flagged for manual review rather than auto-migration.

Output is a structured report: file, line, matched pattern, confidence, corpus entry ID. Nothing is
migrated at this stage.

### 3.3 The migrator

Generate the actual code change from a matched call site plus its corpus entry.

- **Deterministic codemods, always preferred where the transformation is mechanical.** Implemented as
  AST-to-AST rewrites (using `ast` + `libcst` for Python, since libcst preserves formatting and
  comments, unlike the stdlib `ast` unparse). Example: `openai.ChatCompletion.create(...)` to
  `client.chat.completions.create(...)` is a deterministic rewrite once the client-instantiation
  migration has run in the same file (the migrator is sequence-aware: instantiate the client first,
  then rewrite call sites to reference it).
- **LLM-assisted, only where the transformation is not mechanical.** Example: a call site with unusual
  surrounding logic (a custom retry wrapper around the old API shape) where a pure AST rewrite risks
  breaking control flow. The LLM proposes a rewrite constrained to the matched span, and the deterministic
  path is always tried first and preferred; the LLM path is a fallback, never the default.
- **Every change is a diff, nothing auto-applies.** Output is a unified diff per file. The CLI's default
  mode is `--dry-run` equivalent (print diff only); an explicit `--apply` flag is required to write files,
  and even then it writes to the working tree for the developer's own review and commit, never force-pushes
  or auto-commits.
- **In the GitHub Action**, the same migrator runs in CI and opens the diff as a PR (or as a suggested
  change on an existing PR) using the run's own scoped, expiring token. It never merges. A human always
  reviews and merges.

---

## 4. Trust architecture

**Tier 1, local CLI.** Code never leaves the developer's machine. The corpus is fetched (read-only) from
the tool's hosted store; the user's source is parsed and rewritten entirely locally. Zero credentials,
zero OAuth, zero install against an org. This is the first-ten-users product and the one shown in the
demo.

**Tier 2, GitHub Action.** Runs inside the customer's own CI, using their own `GITHUB_TOKEN`: scoped to
that single workflow run, auto-expiring at job completion, declared explicitly in the customer's own
workflow YAML, revocable at any time by deleting that one file. The founder never holds a standing
credential to any customer repo.

**Why not a GitHub App with a "PR-only" scope:** that scope does not exist. Opening a pull request via
the GitHub API requires `contents: write` (to push the branch) plus `pull_requests: write`. `contents:
write` is functionally full push access to the repo, and any competent security reviewer at a
prospective customer will read it that way. Proposing a narrower "just let me open PRs" scope signals
not understanding GitHub's permission model, which is worse than not having the feature. The Action
approach sidesteps this entirely: there is no persistent app installation, no cross-customer credential
of any kind, and the trust boundary is the customer's own CI config, which they already trust because
they wrote it.

---

## 5. Scope: v0 vs later

**v0 (48-hour build, ships for demo):**
- One provider fully supported end to end: OpenAI Python SDK v0-to-v1 migration (client instantiation,
  `ChatCompletion.create` to `chat.completions.create`, error class renames). Hand-authored, reviewed,
  deterministic codemod.
- Matcher: Python AST-based call-site detection for the OpenAI SDK surface, with confidence tagging.
- Corpus: minimum viable, 2-3 providers with real ingested entries (not just OpenAI) to demonstrate the
  mechanism generalizes, even if only OpenAI has a full migrator.
- CLI: `molt scan` (report only) and `molt migrate --apply` (write diffs), local, no network calls
  except fetching the corpus.
- GitHub Action: thin wrapper around the same CLI, running `molt scan` in CI and posting results as a
  PR comment or opening a fix-branch PR.

**Later (explicitly deferred):**
- Full corpus coverage across many providers and both directions of the OpenAI v1-to-v2-and-beyond
  churn as it happens.
- JS/TS matcher and migrator (tree-sitter-based), currently Python-only.
- Automatic corpus updates on a schedule (v0 corpus is manually curated and static for the demo window).
- A web dashboard, hosted history of past migrations, team accounts, billing.
- Confidence-calibrated auto-apply without human review (never planned; always a manual `--apply`).

---

## 6. Non-goals

- **Not provider-side SDK generation.** That's Speakeasy, Fern, the (now wound-down) Stainless. Those
  serve the provider generating client libraries from their own spec. This tool serves the consumer of
  someone else's SDK.
- **Not detection-only alerting.** That's oasdiff, Bump.sh, APIContext. Telling a developer something
  broke without fixing it is half the job and the half that's already commoditized.
- **Not dependency version bumping.** That's Dependabot, Renovate. A version bump PR with no code change
  is not a migration; Renovate's own docs admit "major updates often have breaking changes which require
  manual changes in your code before they can be merged." This tool is that manual-change step,
  automated.
- **Not framework or language migration.** That's OpenRewrite, Moderne. Those target first-party
  framework upgrades (Java 8 to 17, Spring Boot). This tool targets third-party AI provider API surfaces
  specifically.

---

## 7. Success metrics, first two weeks post-launch

Countable, not aspirational:
- Number of distinct GitHub repos that run `molt scan` at least once (via CLI telemetry opt-in or Action
  install count).
- Number of migrations where `molt migrate --apply` was run and the resulting diff was committed (a
  proxy for "the fix was trusted enough to use").
- Number of distinct providers/corpus entries actually matched against real user code (validates the
  corpus is general, not a one-provider demo).
- Number of GitHub Action installs (workflow YAML additions) versus CLI-only usage, to see which
  distribution channel actually gets adopted.
- At least one unsolicited inbound (issue, DM, or comment) reporting a bug or requesting a new provider,
  as the first real signal of external use beyond the founder's own testing.

---

## 8. Open questions and risks

- **F2, honestly: no company today pays a named vendor for this.** The current "budget line" is invisible
  engineering hours spent by whoever gets paged when the SDK breaks. There is no existing line item to
  displace, which is the single biggest open risk in this application. Framing: the budget line is
  currently invisible engineering hours; the ask is to make it a line item. This must be backed by at
  least one real pilot user or interested party before submission, not asserted on faith.
- **Corpus freshness after the 48-hour build.** The v0 corpus is manually curated and will go stale
  within weeks unless the ingestion pipeline (section 3.1) is run again. No scheduled automation exists
  yet; this is deferred, not solved.
- **Matcher false negatives on unusual code shapes** (dynamic imports, monkey-patched SDK objects,
  wrapper libraries around the provider SDK) are expected and reported as low-confidence or missed
  entirely rather than silently wrong. The v0 demo is chosen specifically to avoid these edge cases.
- **Competitive response speed.** Per F7, a funded competitor or an existing player (Postman/Akita, or a
  detection company adding a remediation layer) could replicate the top-N-provider corpus in weeks. The
  defensible claim is founder speed and focus on AI-provider churn specifically, not data moat.
- **Whether AI providers themselves eventually offer this** (a provider-authored migration tool, the
  RFS's own framing of "provider updates customer codebases"). If a provider ships this for their own
  SDK, it directly competes with this tool's single best-covered provider. Mitigated only by covering
  multiple providers, which no single provider has incentive to do for competitors' SDKs.
