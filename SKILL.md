---
name: project-upgrade-radar
description: Use whenever someone proposes adopting a GitHub repo, library, plugin, AI tool or technique, whenever a project's stack may be outdated, and whenever you are tempted to refuse an upgrade because it means "rewriting everything". This skill turns that refusal into a scored evaluation, an incremental migration plan behind an approval gate, and a dated tech-radar sweep instead of a from-scratch rewrite. Also use for dependency modernization, framework migrations, build-tool or runtime swaps, "is this worth switching to", and keeping a codebase on current releases.
---

# Project Upgrade Radar

Agents drift toward the stack they were trained on and then defend it. They
reject a good upgrade as "too much refactoring" and keep a dying dependency
alive for years. This skill replaces that reflex with three cheap artifacts:
a verdict with evidence, a migration plan, and a dated radar entry.

The goal is not novelty. The goal is that every "no" and every "yes" is
earned with evidence about *this* project, and that the answer is revisitable
instead of permanent.

## The hard rule

An upgrade is never refused by default, and never adopted by default. It gets
one of three verdicts, and each verdict needs evidence written down:

- **Adopt** — worth the measured cost.
- **Adopt later** — worth it, but blocked by a named trigger (release X, API
  removed, test coverage reaches N%, other migration lands first).
- **Keep** — not worth the cost *now*, with a revisit date and a trigger.

"The whole thing must be rewritten" is not a verdict. It is a failure to find
the incremental path. Almost every real migration is reversible in slices.

## Step 0 — Baseline before opinion

You cannot say "too risky" or "cheaper" without numbers. Collect, in one pass:

- Runtime and package versions actually installed (lockfile, not `package.json`
  ranges; `py -m pip freeze`; `cargo tree`; `go list -m all`).
- Build and test commands, and their current pass/fail state.
- Bundle size, install time, cold start, LOC and file count of the touched area.
- Which modules import the dependency or use the replaced pattern
  (`rg "from ['\"]<pkg>"`, `rg "<api_call>"`). That call count *is* the blast
  radius, and it decides the plan's shape.

If the project has no working test or build baseline, say so up front: that is
the first migration task, not a reason to refuse.

## Step 1 — Radar: find candidates without inventing them

Never list a tool, repo, account or article you have not opened. A source is
valid only with a live URL you fetched, the date, and one line of why it
matters here.

Discovery is dynamic; the exact sources change, so search instead of trusting
a frozen list. Query patterns and verification rules live in
`references/sources.md`. In short:

- **Existing dependencies:** read their release feeds and changelogs first.
  Upgrading the dependency you already have usually beats adding a new one.
- **GitHub:** search by topic and recency (`topic:react-native pushed:>2025-06-01
  stars:>500`), then check the repo yourself: last commit, commit cadence,
  contributor count, open/closed issue ratio, issues answered in the last 30
  days, license, release notes quality.
- **Aggregators and social sources:** newsletters, awesome-lists, Hacker News,
  Reddit, and the short-form video accounts that surface new tools. Treat every
  mention as a lead, never as proof. Verify the lead at the source repo.
- **Freshness of the source itself:** a channel that stopped posting 18 months
  ago is not a radar. Score sources on recency and track-record, and drop the
  dead ones.

Minimum evidence bar before a candidate reaches the scorecard:

- Released and maintained: a release or commit in the last 12 months.
- Alive: issues answered recently or an active maintainer group.
- Legal: a license compatible with this project.
- Real: the repo, docs page or demo actually loads.

Half of the value of this step is killing candidates early, so the remaining
evaluation is cheap.

## Step 2 — Score, don't vibe

Use `references/scorecard.md`. Score only what changes the decision:
problem fit, maintenance health, adoption and docs, license and lock-in,
runtime/build cost, migration blast radius, reversibility, and the cost of not
switching.

Two rules keep scores honest:

- **Score the cost of doing nothing.** Keeping a vulnerable, unmaintained, or
  framework-blocking dependency has a price too, usually paid by every future
  feature.
- **Blast radius is measured, not guessed.** Use the Step 0 call count. A
  package with 4 call sites is a different decision from one with 400.

Write the verdict and the three facts that drove it. A verdict without
counters is a mood.

## Step 3 — Plan in slices, behind a seam

Read `references/migration-playbook.md` for the pattern per stack. The shape is
always the same:

1. **Pin the baseline.** Lockfile committed, tests green, numbers recorded.
2. **Introduce a seam.** One adapter, interface or feature flag so old and new
   paths coexist. Never a big-bang replacement in the same commit.
3. **Move one slice.** Smallest caller group, tests first, one commit.
4. **Compare against baseline.** Same metrics from Step 0.
5. **Expand or revert.** Revert is a normal outcome; both must be cheap.
6. **Remove the old path only after** the new path has survived real use.

For each slice give: files touched, risk, test to add, rollback command,
estimated effort (S/M/L, not hours), and the observable metric that proves it
worked.

## Step 4 — Approval gate

Present the Upgrade Brief (`references/brief-template.md`) and stop. Wait for
an explicit yes before changing code. The human decides; you supply the
evidence and the cheapest path.

When the answer is "adopt later", record the trigger as a task or comment, so
the decision cannot quietly rot. Then shame-free move on: a deferral with a
trigger is a decision, not a failure.

## Step 5 — Report, so the radar stays honest

After the slice lands, append one dated line to the project's upgrade log
(`docs/upgrades.md` or the PR description): candidate, verdict, evidence link,
what changed, metric before/after, revisit date. That log is what stops the
next agent from re-litigating the same decision with the same wrong memory.

## Phrases to catch yourself using

| You think | Do this instead |
|---|---|
| "That would require rewriting the whole app." | Count the call sites. Name the seam. |
| "This version works, upgrading is risky." | Quantify the risk you already carry. Check CVEs and release age. |
| "I don't know this library, so I'll keep the old one." | Read its docs and release notes. Ignorance is not a reason. |
| "It's the newest thing, let's use it." | Score maintenance health and blast radius. Novelty is not a reason either. |
| "Too many changes at once." | That is exactly why the plan has slices. |

## Anti-patterns

- Rewriting from scratch to avoid designing a seam.
- Adding a second library that duplicates an existing one instead of upgrading
  or removing the first.
- Upgrading everything in one "chore: bump deps" commit where nothing can be
  attributed or reverted.
- Presenting a plan with no baseline numbers and no rollback.
- Citing sources you did not open, or an account's video as if it were
  documentation.
- Deferring with no date and no trigger.

## Files

- `references/sources.md` — how to find and verify current sources.
- `references/scorecard.md` — rubric, weights and thresholds.
- `references/migration-playbook.md` — seams and slice patterns per stack.
- `references/brief-template.md` — the output format.
