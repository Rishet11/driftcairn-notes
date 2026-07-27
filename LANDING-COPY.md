# LANDING-COPY.md — MOLT

Text blocks only. Paste into whatever page gets built. Developer audience, plain register, no marketing language.

---

## Headline options (under 12 words, mechanism not benefit)

1. Detects the breaking SDK change. Writes the migration diff.
2. Your AI provider shipped a breaking change. This finds every call site.
3. Diffs the SDK, matches your code, opens the fix as a PR.
4. Not a changelog reader. A codemod generator for AI SDK breakage.
5. Scans your repo against every known breaking change. Patches it.

## Subheads (top 2)

**Headline 1: "Detects the breaking SDK change. Writes the migration diff."**
Subhead: Runs against stripe-node, openai, anthropic and other fast-moving SDKs. Finds the call sites in your code, not just the changelog entry.

**Headline 3: "Diffs the SDK, matches your code, opens the fix as a PR."**
Subhead: Local CLI for a one-time scan. GitHub Action for every push. Your code never leaves your infrastructure either way.

---

## What it does

**Detect.**
Compares two SDK versions and extracts every breaking change: renamed methods, removed fields, changed enums, altered response shapes. Built on a maintained corpus of provider release notes, changelogs and migration guides, parsed and structured, not re-read by an LLM at runtime.

**Match.**
Walks your codebase's AST to find every call site that touches the changed surface. Not a text grep for a method name; it resolves imports and call chains, so a renamed field three layers deep in a response object still gets flagged.

**Migrate.**
Generates the actual code change; a diff you can review, not a natural-language suggestion. For CLI use, prints the diff to your terminal. For the GitHub Action, opens it as a PR in your own repo, under your own CI.

---

## Terminal example

```
$ molt scan --provider stripe --from 20.x --to 22.x

Scanning: 1,204 files, 340 files import stripe-node

[BREAKING] stripe-node 20 -> 22
  ✗ Checkout.Session.line_items now paginated; direct array access removed
  ✗ PaymentIntent.capture_method enum value 'manual_preferred' removed
  ✗ Refund.metadata type changed: Record<string,string> -> Record<string,string|null>

Affected call sites: 7 files, 14 locations
  src/billing/checkout.ts:42
  src/billing/checkout.ts:88
  src/webhooks/refund-handler.ts:19
  ... 11 more

Diff preview (src/billing/checkout.ts:42):

- const items = session.line_items;
+ const items = (await stripe.checkout.sessions.listLineItems(session.id)).data;

Run `molt fix --apply` to write all 14 changes, or `molt fix --pr` to open a branch.
```

---

## Trust section

Your code does not leave your machine, and we designed it that way on purpose, not as a feature we bolted on after someone asked.

**The CLI.** Runs locally. Reads your source tree, reads a local copy of the breaking-change corpus, writes a diff to your terminal or your filesystem. No network call carries your source code anywhere. You can run it with no network access at all once the corpus is cached. Check the source; it's a static binary plus a JSON corpus, not an API wrapper.

**The GitHub Action.** Runs inside your own CI, on your own runner, under your own `GITHUB_TOKEN`. That token is scoped to the single workflow run that invoked it, expires automatically when the job ends, and is declared entirely in a YAML file you control. We never hold a standing credential to your repo. We never see your code outside a run you triggered. To revoke access completely: delete `.github/workflows/molt.yml`. That's the entire trust boundary. No app to uninstall, no OAuth grant to hunt down in a settings page, no support ticket to file.

We do not ask for `contents: write` at install time, because there is no install. The Action requests exactly the permissions declared in the workflow file for that run, and nothing persists after it.

---

## What this is not

- Not SDK generation. We don't build SDKs for API providers; that's Speakeasy, Fern, the old Stainless.
- Not breaking-change alerting. We don't just tell you something broke; that's oasdiff, Bump.sh, APIContext.
- Not a dependency bot. We don't bump package.json versions; that's Dependabot, Renovate. Your version can stay pinned and we still find the breakage in your code.
- Not a framework migrator. We don't touch your React or Spring Boot version; that's OpenRewrite, Moderne. We're scoped to third-party API and SDK calls only.

---

## Pricing (provisional, subject to change)

**Free.** CLI, unlimited local scans, community corpus (top providers, community-contributed migrations). No account required.

**Pro, ~$29/month per developer (provisional).** Full corpus access: every tracked provider, faster update cadence on new breaking changes, priority coverage requests.

**Team, ~$99/month for up to 10 seats (provisional).** GitHub Action, shared corpus cache across the org, PR-based migrations on every dependency bump.

Provisional. Pricing is untested and will change once real teams are using it.

Numbers are placeholders. Nothing here is final until real usage tells us what people will pay.

---

## FAQ

**Why not just read the changelog?**
You can, for one provider, once. This exists because you have several providers, each shipping changes on their own schedule, and reading every changelog line by line and then manually finding every affected call site in a large codebase is the part that doesn't scale. The changelog tells you something changed. This tells you where, in your code, it matters.

**What happens when you get a migration wrong?**
The diff is generated, not auto-merged. You review it like any other PR before it touches your codebase. If a migration is wrong, that's a corpus bug, we fix the source-of-truth entry and regenerate, and we want to hear about it; open an issue with the diff that misfired. We are not going to pretend zero false positives on day one. We'd rather tell you where our confidence is weaker (renames: high confidence; behavioral changes to response shape: lower, flagged as needs-review) than ship silent overconfidence.

**How is this different from Dependabot?**
Dependabot tells you a new version exists and opens a PR bumping the number. It doesn't know what changed inside the SDK or whether your code still compiles against it. We start where Dependabot's PR would fail CI: we read the actual breaking changes, find your affected call sites, and write the code fix. You could run both; Dependabot bumps the version, we fix what breaks.

**What if you shut down?**
The CLI works offline against a cached corpus snapshot; it does not phone home to function once you have it and a local copy of the data. If we shut down, the CLI keeps working against whatever corpus version you last synced; it just stops receiving new provider coverage. The GitHub Action is a single YAML file in your repo; if we disappear, delete it and you're back to your existing CI, no residue.

**Isn't this just an LLM prompt wrapper?**
No. The corpus is a structured, versioned dataset built from provider release notes and migration guides, maintained deliberately, not regenerated by an LLM guessing at runtime. Call-site matching is AST-based, not text search. An LLM may assist in drafting corpus entries during ingestion, but the diff you get is generated from that structured entry plus your parsed code, and is reproducible; the same scan gives you the same diff twice.

---

## Closing CTA

Install the CLI, point it at your repo, run one scan. If it finds nothing, it cost you thirty seconds. If it finds something, you just found out before your CI did.

`npm install -g molt-cli && molt scan --provider openai`
