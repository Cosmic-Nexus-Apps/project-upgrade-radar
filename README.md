# project-upgrade-radar

An agent skill that turns "we'd have to rewrite everything" into a scored
evaluation, an incremental migration plan behind an approval gate, and a dated
tech-radar sweep.

Agents get attached to the stack they were trained on. Ask them to adopt a
better library from GitHub and they often refuse, or propose a from-scratch
rewrite, or silently stay on a two-year-old dependency. This skill gives them a
method instead of a reflex:

1. Measure the project before forming an opinion.
2. Find candidates from live sources, verify them at the primary repo, and kill
   the dead ones early.
3. Score against a rubric that includes the cost of *not* switching.
4. Plan the migration in reversible slices behind a seam.
5. Stop and wait for approval before touching code.

## What it prevents

- Reflexive refusal of good upgrades.
- Big-bang rewrites where a slice would do.
- "Chore: bump deps" commits with no attribution and no rollback.
- Stale stacks, unpatched CVEs, and repeated re-litigation of the same decision.
- Hallucinated sources and hype-driven adoption.

## Install

Any agent harness that reads `SKILL.md` folders works.

```bash
git clone https://github.com/<you>/project-upgrade-radar.git
```

- **Claude Code / OpenCode / Cursor with skills support:** copy the folder into
  your skills directory, e.g. `~/.claude/skills/project-upgrade-radar/` or
  `~/.config/opencode/skills/project-upgrade-radar/`.
- **Project-scoped:** place it under `.claude/skills/`, `.cursor/skills/` or
  `.opencode/skills/` in the repository that should use it.
- **Other harnesses:** paste `SKILL.md` into the system prompt or the agent's
  instruction file and keep `references/` next to it.

## Layout

```
SKILL.md                            the workflow
references/sources.md               how to discover and verify sources
references/scorecard.md             rubric, thresholds, verdict rules
references/migration-playbook.md    seams and slice patterns per stack
references/brief-template.md        output format
```

## Usage

Mention it explicitly, or let the description trigger on prompts like:

- "This repo does X better, should we use it?"
- "Our React Native version is two years old, can we upgrade?"
- "Find what's new in our stack and whether any of it is worth adopting."
- "I'd like to replace our date library."

Output is an Upgrade Brief with a verdict, the evidence behind it, a sliced
plan, a rollback, and one question for the human.

## Design notes

- **Evidence over vibes.** Every score of 1 or 5 carries a link or a measured
  number.
- **Refusal is allowed, stagnation is not.** "Keep" is a valid verdict, but it
  needs a cost-of-keeping list and a revisit trigger.
- **Sources are dynamic.** No frozen list of accounts; a method plus
  verification, so the radar does not rot with the skill.
- **Approval gate.** The agent plans and waits; the human decides.

## License

MIT. See `LICENSE`.
