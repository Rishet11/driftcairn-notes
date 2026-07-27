# BUILD-48H.md — hour-by-hour build plan

Executed solo by the founder. Target: a filmable, real, unfaked demo of OpenAI Python SDK v0-to-v1
migration. Roughly 20 usable hours exist against a ~40-hour nominal plan below; treat every block's cut
line as the real plan and the full block as the stretch goal. Build the demo target app FIRST. The demo
is the deliverable; everything else exists to serve it.

---

## Hour 0-2: scope lock and the demo repo

**Goal:** a deliberately-broken target app exists and is provably broken, before any tool code is
written.

**Deliverable:** a small Flask app, `demo-app/`, with 2-3 files that call the OpenAI SDK the old (v0)
way, plus a passing pytest suite that mocks the OpenAI client so tests are green under v0.

**Approach:**
```
mkdir demo-app && cd demo-app
python -m venv venv && source venv/bin/activate
pip install "openai==0.28.1" flask pytest
```
Write `app.py` (Flask route calling `openai.ChatCompletion.create(...)`), `chatbot.py` (a small module
with `openai.api_key = os.environ["OPENAI_API_KEY"]` at import time, plus a helper function that catches
`openai.error.RateLimitError`), and `test_chatbot.py` (mocks `openai.ChatCompletion.create`, asserts
green under v0.28.1).
```
git init && git add -A && git commit -m "v0: working app on openai==0.28.1"
pytest -q   # confirm green, screenshot/terminal-record this
```

**Cut line:** if behind, cut to 2 files (skip a separate `chatbot.py`, put everything in `app.py`) but
never cut the passing-tests-on-v0 step. That green run is the "before" half of the demo's proof.

---

## Hour 2-8: the matcher

**Goal:** Python AST parser that finds OpenAI SDK v0 call sites in arbitrary source and reports them with
confidence, no rewriting yet.

**Deliverable:** `molt/matcher.py`, a CLI subcommand `molt scan <path>` that prints file, line, matched
pattern, confidence for each of the three v0 patterns.

**Approach:** use Python's stdlib `ast` module (no third-party dependency needed for a Python-only v0).
Walk the tree for three shapes:
1. `Call` nodes where the func resolves (via import tracking: `import openai`, `import openai as ai`) to
   `<alias>.ChatCompletion.create`.
2. `Assign` nodes where the target is `<alias>.api_key` at module scope.
3. `ExceptHandler` / `isinstance` checks referencing `<alias>.error.<AnyError>`.
Track import aliases in a first pass over `Import`/`ImportFrom` nodes so `import openai as ai` still
resolves. Confidence: high if alias resolution is unambiguous, medium if the alias is reassigned or
shadowed, low otherwise (flag, don't count).

**Cut line:** if AST-walking runs long, hardcode the three shapes as top-level checks against a single
resolved alias name (skip alias-reassignment edge cases entirely) rather than building a general
resolver. The demo app only needs `import openai` handled.

---

## Hour 8-16: the migrator (the one migration that must work perfectly)

**Goal:** deterministic codemod that rewrites all three v0 patterns to v1, given the matcher's output.
Depth over breadth: this is the single migration shown on camera, so it must be flawless on the demo repo
and reasonably robust beyond it.

**Deliverable:** `molt/migrator.py`, wired to `molt migrate <path> --apply`, producing a real `git diff`
that:
- Rewrites `openai.api_key = X` to inserting `client = OpenAI(api_key=X)` (add the import
  `from openai import OpenAI` if missing).
- Rewrites `openai.ChatCompletion.create(...)` to `client.chat.completions.create(...)`, threading the
  `client` variable into scope (module-level client if the original assignment was module-level).
- Rewrites `openai.error.RateLimitError` to `openai.RateLimitError` (and other v0
  `openai.error.X` to v1 `openai.X` renames actually present in the demo app).

**Approach:** use `libcst` (`pip install libcst`) instead of stdlib `ast` for the actual rewrite, since
libcst preserves formatting, comments, and blank lines, which matters on camera (a mangled diff looks
fake). Write a `libcst.CSTTransformer` per pattern. Sequence matters: run the client-instantiation
transform first so the call-site transform can reference the resulting variable name.

```
pip install libcst
```

Test against the demo app specifically, then rerun the demo app's own test suite after rewrite (mocks
still need updating to the v1 client shape, decide now whether the test file is in-scope for the
migrator too, likely yes since it also calls the old SDK shape).

**Cut line:** if the client-instantiation-to-call-site variable threading proves fragile, hardcode the
assumption "the client variable is always named `client` at module scope" rather than building general
scope resolution. This is acceptable to state on camera as a v0 limitation. Do not cut the deterministic
approach itself for an LLM-only rewrite; the deterministic path is the credibility of the whole pitch.

---

## Hour 16-22: the corpus, minimum viable

**Goal:** show the mechanism is general, not a single hardcoded migration bolted onto a demo. Ingest 2-3
providers' worth of real breaking-change entries into a stored, structured format.

**Deliverable:** `corpus/` directory (or SQLite file) with real entries for OpenAI v0-to-v1 (already
built, formalize as data not code), plus at least one entry each for two more providers, sourced from a
real primary source per entry (an actual changelog line, an actual GitHub diff, or an actual Deprecation
header capture).

**Approach, fastest real path:**
- Anthropic SDK: pull one real breaking change from `anthropic-sdk-python`'s CHANGELOG (a class rename
  or parameter rename), record as a corpus JSON entry with source URL.
- Google Gemini SDK (`google-genai`): same, one real entry from its changelog or release notes (the
  `google-generativeai` to `google-genai` package rename itself is a strong, real, citable example).
Store each as `{provider, old_pattern, new_pattern, change_type, source_url, confidence, migrator_status:
"planned"|"implemented"}`. Only OpenAI has `migrator_status: implemented`; the others are corpus-only,
and that's the honest, statable v0 scope.

**What a partner will probe here, and the answer:** "is this just one hardcoded migration?" Answer: no,
the corpus schema and matcher are provider-agnostic; only the migrator's codemod authoring is currently
OpenAI-only because codemod authoring is deliberately the highest-effort, highest-precision step and v0
prioritizes doing one perfectly over three badly. Show the corpus file with real entries for 3 providers
as proof the storage and ingestion pattern generalizes.

**Cut line:** if time is short, cut to corpus entries for 2 providers instead of 3, and cut the second
provider's entry down to one already-published, easily-verified fact (e.g. the `google-generativeai` to
`google-genai` rename) rather than researching something obscure. Never cut this block to zero; a single
provider undermines the "corpus, not a hack" claim in section 3.1 of PRD.md.

---

## Hour 22-28: CLI wrap and GitHub Action wrapper

**Goal:** the tool feels like a real product, not a script, and the GitHub Action exists even if only
demoed locally (not necessarily published to the Marketplace).

**Deliverable:** a proper CLI entry point (`pip install -e .` installable, `molt` command available on
PATH) with `molt scan` and `molt migrate --apply` subcommands, clean help text, and a
`.github/workflows/molt.yml` example workflow file that runs `molt scan` in CI on pull requests.

**Approach:**
```
# pyproject.toml with console_scripts entry point
pip install -e .
molt scan demo-app/
molt migrate demo-app/ --apply
```
For the Action: a minimal workflow YAML showing `permissions: contents: read` (scan-only mode needs no
write access at all, which is itself a strong trust-story beat) triggering on `pull_request`, running
`pip install molt && molt scan .` and posting the report as a job summary or PR comment via
`GITHUB_TOKEN`. Do not build a hosted GitHub App; per PRD.md section 4, the Action running in the
customer's own CI on their own token is the whole trust story, and a hosted app is out of scope for 48
hours.

**Cut line:** if time is tight, ship the CLI polish fully (it's what's filmed) and reduce the Action to a
single committed YAML file plus a screenshot of it running once in a test repo's Actions tab, rather than
a fully polished multi-job workflow.

---

## Hour 28-34: recording the demo

**Goal:** one continuous, unfaked terminal recording proving the tool works.

**Shot list, in order:**
1. Show `demo-app/` in an editor, briefly, on `openai==0.28.1`. Show `pytest -q` passing green.
2. `pip install --upgrade openai` (live, on camera, real network call).
3. `pytest -q` again. It fails with the real `AttributeError: module 'openai' has no attribute
   'ChatCompletion'` (or `AuthenticationError`/similar depending on exact failure surface, whatever
   actually happens, unscripted).
4. `molt scan demo-app/` prints the matched call sites and confidence.
5. `molt migrate demo-app/ --apply`.
6. `git diff` shown in full, across the 2-3 files, demonstrating the client-instantiation change and the
   call-site rewrite and the error-class rename.
7. `pytest -q` one more time (after updating/regenerating the mock in the test file if the migrator
   handles that, or manually adjusting the mock target if not, state honestly which). Green.
8. Optional: a real (not mocked) call to the OpenAI API returning a genuine completion, to prove the
   migrated code actually runs against the live API, not just passes mocked tests.

**Exact commands, in order (for a terminal recording tool like `asciinema` or just screen record):**
```
cd demo-app
source venv/bin/activate
pytest -q
pip install --upgrade openai
pytest -q
molt scan .
molt migrate . --apply
git diff
pytest -q
python app.py &          # optional live call
curl localhost:5000/chat -d '{"message":"hello"}' -H 'Content-Type: application/json'
```

**Cut line:** if the optional live-API call risks failing on camera (rate limits, key issues), cut it and
end on the green `pytest -q` re-run, which is already the core proof. Do not fake or pre-render any step;
if a step is cut, it's omitted, not simulated.

---

## Hour 34-40: buffer and second-best demo path

**Goal:** slack for anything that broke in hours 0-34, plus a fallback if the migrator isn't fully
reliable by recording time.

**Second-best demo path, if the migrator has a real bug under recording:** narrow the demo app itself
further, to only the `ChatCompletion.create` to `chat.completions.create` rewrite (drop the client-
instantiation and error-class rewrites from the filmed demo, keep them in the corpus/matcher as
"detected but manual fix for now"). A smaller, 100%-reliable single-pattern demo beats a broader, flaky
one on camera.

**Decision tree if behind schedule at hour 28:**
- Matcher/migrator not reliable on the full 3-pattern demo → cut to the single-pattern fallback above.
- Corpus for 2nd/3rd provider not done → cut to OpenAI-only corpus, be ready to state honestly in the
  application that broader corpus is hour-16-22 scope not yet done, not overclaim.
- GitHub Action not wired → cut it entirely, demo CLI only, mention the Action as designed (PRD.md
  section 4) but not built, rather than faking a screenshot.
- Recording itself glitches → re-record; do not edit/splice failed takes into a fake continuous take.

---

## What NOT to build

No auth. No billing. No dashboard. No landing page. No multi-language support (Python only for v0). No
user accounts. No hosted GitHub App or Marketplace listing. No corpus auto-update scheduler. The demo
repo, the CLI, and the corpus data files are the entire deliverable. Anything else is scope creep against
a 20-hour clock.
