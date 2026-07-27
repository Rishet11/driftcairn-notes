# OUTREACH.md — first ten users, one pilot before deadline

Deadline: July 27 2026, 8pm PT = July 28, 08:30 IST. Roughly 26 hours from now.

Goal ranked: (1) one real pilot user who actually runs the CLI against a real repo and gives feedback, (2) as many of the first ten as reachable, (3) a defensible, honest line for the application form.

---

## Named, reachable targets from F1 evidence

**egorfine (HN, news.ycombinator.com/item?id=47830575, 2026-04-20).** Wrote the Stripe v21/v22 rant, said he built his own Stripe SDK from scratch out of frustration. This is the single best-fit person in the whole brief: he has already done manual remediation work MOLT automates. Reach him by replying directly in that HN thread (it's still crawlable, replies to old threads do get seen if the person still gets HN notifications, and worst case it's public and others in that thread see it too). Do not cold-email; he hasn't published one that we've verified. Lead with acknowledging his specific pain, not a pitch.

**aayushpagare21-compcoder (GitHub, github.com/PostHog/posthog/issues/65834, 2026-06-24).** Filed the PostHog Batch Export enum breakage issue. Reachable directly as a comment on that open issue. This is the single lowest-friction channel: he is present, engaged, and the issue is unresolved, so a comment offering a working detection example for his exact case reads as helpful, not spammy.

**freedomben (HN, news.ycombinator.com/item?id=44578490, 2025-07-16).** Called Cloudflare API changes "several miserable days." Older thread (a year old), lower odds of a reply, but worth a comment; costs nothing and if he has email notifications on for that thread it'll land.

Priority order for the 26-hour window: aayushpagare21-compcoder first (freshest, most engaged, clearest single reproducible pain point to build a demo around), egorfine second (highest quality potential pilot, do this personally), freedomben third (lowest odds, do it but don't wait on it).

---

## Channels

- **HN Show HN** (news.ycombinator.com/showhn.html). Rules: title must start with "Show HN:", must be something you made, first-person, no marketing fluff, and you (the actual builder) must be the one posting and replying in comments for at least the first few hours. Post between 13:00-16:00 US Eastern (best HN traffic window; that's 22:30-01:30 IST) if timing allows within the 26 hours; if not, post as soon as the demo is real rather than wait for the ideal window, since a working Show HN posted off-peak still beats a polished one that misses the deadline.
- **r/programming** (reddit.com/r/programming). General audience, high traffic, strict self-promo rules; frame as "I built a tool for X" with genuine detail, not a link-drop.
- **r/devops** (reddit.com/r/devops). CI/CD-relevant audience for the GitHub Action angle specifically.
- **r/Python** and general dev subreddits if the CLI has a Python-facing angle; skip if the demo is Node-only, don't force a fit.
- **r/LocalLLaMA** (reddit.com/r/LocalLLaMA). AI-SDK-churn audience overlaps here, people running multiple model providers feel this pain directly.
- **GitHub issue threads with active migration pain.** Search github.com/issues for terms like "breaking change" + provider names (stripe, openai, anthropic, posthog, cloudflare) filtered to recent, open, commented issues. Comment with a concrete example run against the exact issue, not a generic pitch.
- **AI-engineering Discords.** No specific server name verified in BRIEF.md; do not fabricate one. If the founder is already in any (e.g. a provider's dev Discord, a YC-adjacent builder Discord), post there with the same peer-sharing tone. Skip if none exist rather than guess a server name.
- **codex-spend's 645 monthly npm downloads.** Concrete mechanism: add a one-line post-install notice (npm `postinstall` script, console.log only, no network call, no telemetry) pointing to MOLT's repo, and add a "Related project" section to codex-spend's README with one sentence and a link. This reaches an audience that has already proven they use AI-agent tooling and care about cost/friction, the closest thing to a warm list that exists.
- **E-Cell DTU, 500+ members.** Not the target audience for a developer tool by default, but useful for: (1) a founder-network amplification post (someone in that network might be a developer or know one), (2) potentially finding a second early user if any member does dev work. Treat as a distribution multiplier, not a primary channel; a personal message to the group beats a generic blast.

---

## Copy-paste outreach messages

**GitHub issue reply (PostHog #65834):**
> Hit similar migrations with enum/type changes across a few AI SDKs and got tired of manually grepping call sites, so I built a small CLI that diffs SDK versions and finds every affected call site in your repo (AST-based, not just text search), then generates the fix as a diff. Not trying to pitch here, genuinely curious if something like this would've caught your `destination.type` break before it hit prod. Happy to share the repo if useful, no obligation.

**HN reply (egorfine's thread):**
> The "two majors in a week" thing is exactly why I built this. It's a CLI that diffs SDK versions, walks your codebase to find every call site the breaking change touches, and writes the actual fix as a diff, not a changelog summary. Built it because I was doing this by hand for OpenAI's SDK and it never stopped. If you want to try it against a real repo I'd genuinely value the feedback, since you've clearly done this migration work more than most.

**Discord/Reddit post:**
> Built a CLI that catches breaking SDK changes (Stripe, OpenAI, Anthropic, etc.) before they hit your CI: diffs two SDK versions, finds every call site in your actual code via AST, generates the fix as a diff. Also ships as a GitHub Action that runs in your own CI on your own scoped token, nothing leaves your infra. Free CLI, would love a few people to try it against a real repo and tell me where it's wrong. Link: [repo]

**Cold email:**
> Subject: quick tool for SDK breaking changes
>
> Hi [name], saw your [issue/post] about [specific breaking change]. I built a CLI that would've caught that: it diffs SDK versions, finds every call site in your repo that touches the change, and writes the fix as a diff you review before merging. Runs locally, nothing leaves your machine, or as a GitHub Action scoped to your own CI token.
>
> Would you be open to running it against a repo you maintain? Genuinely want to know where it breaks. No cost, no obligation, just looking for real feedback before I take this further.
>
> [name]

---

## Show HN post

**Title:** Show HN: MOLT, detects breaking AI SDK changes and generates the fix instead of only an alert

**Body:**
> I got tired of Stripe, OpenAI and Anthropic shipping breaking SDK changes with no reliable way to know what in my code actually broke. Changelogs tell you something changed. Dependabot bumps a version number. Neither tells you which of your call sites now fail.
>
> MOLT diffs two SDK versions, walks your codebase's AST to find every affected call site, and generates the migration as a diff you review, not an LLM guess at runtime. There's a local CLI (your code never leaves your machine) and a GitHub Action that runs in your own CI under your own auto-expiring token; delete one YAML file and access is gone.
>
> Built this because I maintain codex-spend (a cost-tracking CLI for OpenAI Codex, 645 monthly npm downloads) and kept hand-migrating my own code every time a provider shipped a breaking change. Would love feedback, especially on where the AST matching gets it wrong.
>
> [repo link]

---

## What counts as a pilot user (honest framing for the form)

A pilot user is: a named individual who installed the CLI, ran it against a real repository they maintain (not a toy repo built to demo the tool), and gave feedback on the output, whether positive or critical. That is defensible. It means "someone used this on real code and told us something," which survives a partner's skepticism.

"One person installed it" is NOT a pilot user. Installing without running it against real code, or running it once with no feedback, is a download, not usage. Do not write "we have a pilot user" if all that happened is a git clone and a `--help` run.

If you get a real pilot in the 26 hours: on the form, say "one developer ([name/handle if they'll allow it, otherwise 'a developer who filed a public issue about API breaking changes'], maintaining [repo type]) ran the CLI against their production codebase and confirmed it caught [specific breaking change]." Cite the specific, falsifiable outcome. Do not round up to "customers" or "users" plural if there is exactly one.

If you get interest but no completed run (someone says "looks useful, will try it" but hasn't run it by submission time): say exactly that. "One developer who filed a public GitHub issue about this exact problem expressed interest and we are following up" is honest and still shows real-world pull. Do not inflate interest into usage.

If nobody responds at all: say "Are people using your product? No" and be ready to explain the outreach attempted (which channels, how many, how recent) as evidence of motion, not evidence of traction. Do not fabricate a number.

---

## 26-hour timeline (IST, interleaved with build)

Assume "now" is roughly 26 hours before the 08:30 IST deadline.

**Hour 0-1 (immediate).** Post the GitHub issue reply to PostHog #65834 and the HN reply to egorfine's thread. These take 10 minutes total and don't depend on the demo existing yet; the ask is "want to try it" which buys lead time while you build. Also add the post-install notice line to codex-spend and push it (5 minutes, one npm publish).

**Hour 1-14 (US nighttime, India daytime/evening).** Build the demo. This is the dead zone for US-audience engagement (roughly 11:30am-1:30am IST corresponds to US late night through early morning), so do not spend attention posting new outreach here; check replies from hour 0 opportunistically, respond fast if egorfine or the PostHog reporter replies (fast reply signals a real human, keeps momentum), otherwise heads-down build.

**Hour 14-18 (India early morning, US Eastern evening prior day / this maps to roughly 8pm-midnight ET the day before).** This window (~4:30am-8:30am IST) is mediocre for both US and India attention; use it for build/test, not outreach. Sleep if needed, this is a 26-hour window, don't burn the founder out before the video and application still need doing.

**Hour 18-22 (India mid-morning to early afternoon = US Eastern very early morning to ~7am).** Low engagement window for HN/Reddit but fine for direct replies (egorfine, PostHog issue) since individuals check notifications on their own schedule. Continue build. Draft the Show HN post and the four outreach message variants now so they're ready to fire in the next window, not written under time pressure.

**Hour 22-24 (India late afternoon/evening = US Eastern ~9am-1pm, prime US HN/Reddit engagement window).** Post Show HN. Post to r/devops and r/programming. This is the single best window in the 26 hours for US developer eyeballs; do not miss it. If the demo isn't fully polished, a working rough demo posted now beats a polished one posted after the deadline.

**Hour 24-26 (final stretch, India night = US Eastern late afternoon).** Monitor and reply to any comments/DMs generated by the Show HN and Reddit posts; a fast, specific reply in the comments is itself pilot-adjacent signal even without a completed install. Finalize the application form's "are people using your product" answer based on whatever actually happened, don't leave it for the last five minutes.

---

## If nobody responds

State it plainly on the form: "Are people using your product? No." Then use the "how do you know people need what you're making" question (Idea section) to carry the weight instead: cite the specific quoted evidence in BRIEF.md (egorfine, the PostHog issue, freedomben), and describe the outreach actually attempted (X GitHub issue comments, Y HN posts/replies, a Show HN) as evidence the founder went looking for a pilot rather than assumed one. Do not write "no one uses it yet but demand is obvious"; write what pain evidence exists, what was tried, and what happened, plainly. YC's own stated fact (57.5% of accepted companies weren't addressing an RFS, 50% weren't making money) supports being honest about pre-traction rather than papering over it with invented numbers.
