# F5: Contract Drift Autopilot - Competitive Analysis

**Idea**: GitHub App that detects breaking internal API contract changes, auto-generates fixes to consumer code, and opens a PR.

**Claimed novelty**: Existing tools DETECT breaking changes and FAIL CI. This one GENERATES THE FIX and OPENS PR automatically.

---

## Competitive Matrix

| Tool | Detects breaking change? | Auto-generates fix? | Opens PR? | Evidence | URL |
|------|---|---|---|---|---|
| **Apollo GraphOS** | Y | N | N | "Identify and validate potential breaking changes before deployment" via schema checks. No mention of client fix generation. CI check only. | https://www.apollographql.com/docs/graphos/platform/schema-management/checks |
| **Buf** | Y | N | N | Breaking change detection is headline feature (`buf breaking --against`). Error output shows field type changes. No auto-fix. Fails check in GitHub Action but does not generate remediation. | https://buf.build/docs/breaking/ |
| **Speakeasy** | Partial | Y | Unclear | SDK generator: parses OpenAPI, generates clients, has GitHub App. Generates code, but no explicit evidence of automatic detection of spec changes triggering PR. Seems manual/scheduled. | https://www.speakeasy.com/product/sdk-generation |
| **Stainless** | Partial | Y | Unclear | SDK generator with GitHub App integration. Generates SDKs from spec. No public docs found confirming automatic breaking-change detection + auto-PR on spec change. | https://www.stainless.com |
| **Fern** | Partial | Y | Unclear | SDK/docs generator. GitHub Action available. Can deploy to GitHub. No explicit language about auto-detecting breaking changes and opening PRs. Appears manual/scheduled. | https://buildwithfern.com |
| **OpenRewrite (Moderne)** | N | Y | Y (manual) | Can write recipes to auto-fix breaking changes. Step 6 of breaking-change guide says "Run the recipe in the repositories that need it" (manual trigger). Can open PRs via Moderne, but breaking-change DETECTION is not automatic. User must manually write/trigger recipe. | https://docs.openrewrite.org/authoring-recipes/automate-breaking-changes |
| **Contract testing (Pact/PactFlow)** | Y | N | N | Pact detects consumer-provider contract violations. No auto-fix or PR generation. Alert/fail-check only. | https://pactflow.io |
| **Optic** | Y | N | N | OpenAPI diff/breaking-change detection. Reported to have folded Jan 2026 (unconfirmed via search, but no active product found). Detection only. | https://optic.dev |

---

## Verdict

**PARTIALLY TAKEN. Erosion detected, but not a hard kill.**

**Closest competitor: Speakeasy (or Fern/Stainless)** for external/SDK use cases.

### The gap:

1. **Detection + auto-fix + auto-PR as a unified product**: Not yet sold by any funded company as a GitHub App for INTERNAL APIs.
   - Speakeasy/Stainless/Fern DO auto-generate code and open PRs, but primarily for SDK distribution (external APIs). No evidence they auto-trigger on breaking-change detection.
   - OpenRewrite CAN auto-fix, but has no automatic breaking-change detection. You write recipes manually.
   - Buf/Apollo/Pact: detection only, no fix.

2. **INTERNAL API focus**: The idea targets service-to-service or backend-to-frontend contracts within a team's infrastructure.
   - Speakeasy/Fern/Stainless target SDK generation for external APIs (they sell SDKs as a product).
   - No competitor found explicitly marketing "watch your internal API schema → auto-fix internal consumers → open PR."

3. **The specific automation**: "When a breaking change is pushed to the API repo, auto-detect it, fix all consumers, and open PRs."
   - OpenRewrite requires manual recipe trigger or batch Moderne runs.
   - SDK generators require manual build/publish trigger.
   - No evidence of automatic schema-change detection as a trigger.

### Risk factors:

- **Speakeasy has GitHub App integration and can auto-generate code.** If they add automatic spec-change detection (watching for new commits to an OpenAPI file), they could converge on this idea in weeks.
- **Moderately funded** (Speakeasy raised $50M+). They have the engineering to build this if they identify it as a wedge.
- **OpenRewrite (Moderne) is well-positioned** if they add automatic API-breaking-change detection + auto-trigger recipes. They can auto-open PRs already.

### Can you still build this?

**Yes, but with caveats:**

- The internal-API-specific angle is defensible (not sold as a product today).
- The auto-detection + auto-fix + auto-PR trilogy is not yet packaged together for internal APIs.
- BUT: Once any of {Speakeasy, OpenRewrite, Fern} adds the detection-trigger layer, they will own this within 3-6 months (they have the code-generation engine already).
- Your window is narrow. You need to (a) ship fast, (b) acquire internal-API users (developers at companies running service-oriented architectures), (c) build switching costs (config, integrations, trust) before a larger competitor commodifies the feature.

### F7 compounding concern:

Why wouldn't Speakeasy bundle this as a free CI check while they're regenerating your SDK anyway? Answer: "We detect breaking changes and auto-fix them automatically, giving you a PR." is a powerful hook to get developers to adopt their SDK generator. This feature is a free add-on for them. **Proprietary data** (your contract history, breaking-change taxonomy) is the only moat, and that's weak—easy to steal via telemetry or reverse-engineer.

---

## Summary

Contract Drift Autopilot is not yet sold as a product. No hard blocker. But the idea is in a vulnerable category: a narrow, automatable workflow that a larger player (Speakeasy, OpenRewrite, or Fern) can bundle for free once they notice it.
