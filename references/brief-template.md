# Upgrade Brief

Use this exact structure. Keep it under one screen unless the migration is
large. The human should be able to answer yes/no from the first three lines.

```markdown
# Upgrade Brief — <candidate> in <project>

**Verdict:** Adopt | Adopt later | Keep
**One-line reason:** <the single fact that decided it>
**Cost:** <effort S/M/L> · **Risk:** low/med/high · **Rollback:** <command>

## Candidate
- Primary source: <live URL, fetched YYYY-MM-DD>
- Found via: <account / list / newsletter, date> (unverified lead, if any)
- License: <SPDX> · Latest release: <version, date>
- Maintenance signals: <last commit, issue response, contributors>
- Replaces: <existing package or pattern>

## Baseline (measured today)
| Metric | Now |
|---|---|
| Version in lockfile | |
| Call sites / impacted files | |
| Bundle / binary / cold start | |
| Tests | <pass count, command> |

## Score
| Criterion | Score | Evidence |
|---|---|---|
| Problem fit | /5 | |
| Maintenance health | /5 | |
| Adoption & docs | /5 | |
| License & lock-in | /5 | |
| Runtime/build cost | /5 | |
| Blast radius | /5 | |
| Reversibility | /5 | |
| **Weighted** | **/5** | |

## Cost of not switching
- <CVE, blocked upgrade, missing feature, perf ceiling, contributor friction>

## Plan (slices)
1. Seam: <file> — no behavior change. Rollback: revert.
2. Slice: <call sites> — tests <names>. Rollback: revert.
3. Slice: <call sites> — ...
4. Remove old path when <condition>.

## Open question for you
<the one decision only the human can make — e.g. acceptable bundle increase>
```

## Short form (small change)

For a dependency patch or a 1–2 file swap, collapse to:

```markdown
Verdict: Adopt. <candidate> <version> replaces <old>.
Evidence: <release date, changelog line, licenses>. Blast radius: <N sites>.
Plan: seam in <file>, port <N> sites, run <tests>, revert = <command>.
Approve?
```

## Rules for the brief

- Cite only URLs you opened; state the fetch date.
- Never present a vendor benchmark as fact without saying it is vendor data.
- Include the "cost of not switching" even when adopting: it justifies the
  work to whoever reads the log later.
- One open question at most. More means the analysis is not finished.
