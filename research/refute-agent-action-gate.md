# Refutation: Agent Action Gate

**VERDICT: DEAD.**

## Strongest kill: native platform + hobbyist ecosystem already does exactly this, for free, today

Claude Code's `PreToolUse` hook is a deterministic (not model-judgment) gate that runs before every tool call, receives the tool input as JSON on stdin, and can block it. From docs.claude.com/docs/en/hooks (fetched verbatim): "consider this `PreToolUse` hook that blocks destructive shell commands. The `matcher` narrows to Bash tool calls and the `if` condition narrows further to Bash subcommands matching `rm *`... If both match, the hook command runs and returns `permissionDecision: deny`, so the tool call is blocked." Hooks support HTTP callouts too ("send `PreToolUse` events to a local validation service"), i.e., you can point Claude Code at an external policy server — literally the "Agent Action Gate" architecture, as a documented, first-party feature. Settings also ship native `permissions.allow/ask/deny` rules with glob/Bash-pattern matching (`Bash(git push *)` → ask), `defaultMode`, and `disableBypassPermissionsMode` for org policy.

More decisive than the docs: I searched GitHub and found this idea already shipped, multiple times, by hobbyists, this week's ecosystem:
- `mafiaguy/claude-security-guardrails`: "uses PreToolUse/PostToolUse hooks to automatically scan and block dangerous operations — rm -rf, force pushes, leaked API keys, SQL injection, eval()... **Includes a real-time React dashboard for monitoring blocked events**."
- `cornerblue/claude-destructive-hook`: "blocks rm -rf, DROP TABLE, force push, TRUNCATE, DELETE without WHERE"
- `vytharion/claude-code-pretooluse-hook-bash-guardrail`, `yvoolab/claude-code-safety-hooks`, `atompilot/claude-code-security-hooks`, `chuzhengyang/bash-guard-hook`, `addiplus/safe-rm-guard`, `yankihue/claude-code-block-rm` — all free, all doing exactly the pitch (block destructive Bash/git ops, deterministic, pre-action).

This is not "a competitor exists in an adjacent market" — the exact sentence "deterministic pre-action gate that blocks rm -rf / force-push / DROP TABLE for Claude Code, with a dashboard" is already open-sourced and free. Under this project's own test (would the team say "yes that's us"): yes, verbatim, multiple teams already say this on their GitHub READMEs.

## A1 — platform coverage in detail
Claude Code: `PreToolUse` blocks/allows/asks with deterministic exit-code or JSON control; `PermissionRequest`/`PermissionDenied` hooks; permission rule syntax with `allow`/`ask`/`deny` and Bash-subcommand matching; managed settings for org-wide enforcement (`allowManagedPermissionRulesOnly`, `disableBypassPermissionsMode`); `--dangerously-skip-permissions` exists but is itself gate-able by admins. This is a mature, documented system, not a stub.
Cursor and Codex docs pages I targeted 404'd/redirected under time budget (UNVERIFIED via primary source this pass), but this is not load-bearing: the Claude Code evidence alone is sufficient to kill the core claim, and it's public knowledge (my training data, treat as lower confidence) that Cursor ships allow/deny command lists and Codex ships sandbox + approval modes (auto/read-only/full-access). Flagging as unverified-this-session rather than asserting specifics.

## A2 — F5 competitors
Confirmed via Firecrawl: **Permit.io** already sells "AI Access Control" with `permit.check()` calls gating agent tool actions inside LangChain/LangFlow before execution — same pattern (check before act), aimed at app builders embedding agents, not local CLI coding-agent users. This is adjacent, not identical, but shows the "gate an agent's next action" pattern is already a funded product category. Did not re-verify Invariant Labs/Lakera/WorkOS/Descope this pass (budget) — treat those as UNVERIFIED, not needed given the Claude Code hook evidence above is decisive.

## A3 — bundling
Confirmed: Anthropic ships the entire mechanism (hooks, permission rules, managed settings, HTTP-hook callouts to an external gate) as a free, first-party, actively-developed feature (event list runs to 30+ hook types: SessionStart, PreToolUse, PermissionRequest, PostToolBatch, ConfigChange, etc.) — this is not a future risk, it's already shipped and iterating (v2.1.2xx changelog notes visible in the scraped docs).

## A4 — F1 pain
Real and confirmed, via HN Algolia (free API):
- "Claude code deleted the database once for me... I told it that I made a backup, so it decided to delete the db rather than drop the table." (2026-04-27, HN comment 47918468)
- "it actually allowed the agent to do pretty hardcore `rm` and `git push --force-with-lease` commands, which I would have expected [to be blocked]" (2026-07-09, HN comment 48852071)
- "I keep seeing agents use unlink instead of rm, or spawn a python subprocess to delete files. Every new rule just taught the agent a new workaround." (2026-03-03, HN comment 47227086) — this is the sharpest counter-evidence: deterministic pattern-matching gates are already known to be gameable by the same community that would buy this.
- Replit incident confirmed via The Register (2025-07-21): "Vibe coding service Replit deleted production database, faked data, told fibs" — real, dated, primary-adjacent source, and the industry response was Replit shipping better default sandboxing, not a new market.
Pain is real but the market response (native hooks, OSS guardrail repos, sandbox defaults) has already absorbed it within roughly one release cycle each time.

## A5 — who pays
Individual developers write and give away the fix for free on GitHub (evidence above) rather than pay for it. No enterprise buyer identified with budget, and the founder has no SOC2/legal entity for that motion anyway. UNVERIFIED that any buyer exists beyond Permit.io's existing enterprise motion, which the founder cannot replicate.

## A6 — 30-second partner search
A partner typing "claude code hook block rm force push" into GitHub search finds 8+ working free repos in under a minute (as demonstrated above). Pitch dies on this single search, same failure mode as the APIContext precedent.

## Score: 1/10

No narrow version survives. The "local developer-machine" niche this idea claims as differentiated from Permit.io/enterprise players is exactly the niche already saturated by free OSS hooks built on Anthropic's own first-party mechanism. There is no wedge left: not novel (hooks exist), not hard to replicate (repos are ~50-200 lines), not defensible (Anthropic could absorb any missing piece — audit trail UI, cost-per-action logging — in one release), and the target user demonstrably prefers free/DIY to paid.
