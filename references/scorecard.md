# Scorecard

Score each criterion 1–5 against *this* project. A high score elsewhere never
compensates for a fatal one: license incompatibility or an unmaintained
dependency is a stop, not an average.

## Criteria and weights

| # | Criterion | Weight | 1 (bad) | 5 (good) |
|---|---|---|---|---|
| 1 | Problem fit | 25% | Solves a side problem, adds a concept | Removes a named pain point measured in Step 0 |
| 2 | Maintenance health | 20% | Dead, unanswered issues, no release in 24 mo | Regular releases, responsive maintainers, security process |
| 3 | Adoption and docs | 15% | No users, no docs, no examples | Used in production, docs match current release |
| 4 | License and lock-in | 15% | Incompatible license, proprietary plugin ecosystem | Permissive, data and code exportable |
| 5 | Runtime/build cost | 10% | Large bundle, new runtime, slow build | Same or smaller footprint |
| 6 | Blast radius (inverse) | 10% | Hundreds of call sites, deep coupling | Few call sites, isolated behind a seam |
| 7 | Reversibility | 5% | One-way data or API migration | Old path stays cheap to restore |

Score 6 as 5 when the measured impacted call sites are under ~20, 3 for 20–100,
1 above ~100 or when the dependency owns persisted data formats.

## Verdict rules

- Any criterion at 1 in #2 or #4 → **Keep** unless a security advisory forces
  movement; in that case **Adopt** a replacement and treat it as an incident,
  not a preference.
- Weighted score ≥ 3.8 and blast radius manageable → **Adopt**, starting with
  the smallest slice.
- Weighted score ≥ 3.8 but a named blocker exists → **Adopt later** with the
  trigger.
- Weighted score < 3.0 → **Keep**, with the cost of keeping written down.
- 3.0–3.8 → judgment call; prefer the option with the smaller blast radius and
  the cheaper rollback, and write the tie-breaker reason.

## Cost of not switching (always score it)

List what the status quo keeps costing: CVEs, blocked framework upgrades,
missing platform features, contributor friction, performance ceiling, paid
support. If this list is empty and small, "Keep" is usually right. If it
contains a blocker, the upgrade is not optional and the only question is the
migration order.

## Evidence required in the brief

For every score of 1 or 5, one link or one measured number. A row like
"Maintenance: 5" with no release date is not a score.

## Example

Candidate: replace hand-rolled date parsing with a maintained library.

| Criterion | Score | Evidence |
|---|---|---|
| Fit | 4 | 3 timezone bugs in the last quarter |
| Health | 5 | Release 2 weeks ago, 40 contributors |
| Docs | 5 | Migration guide from legacy API |
| License | 5 | MIT |
| Cost | 3 | +18 kB gzip |
| Blast radius | 4 | 14 call sites, one adapter file |
| Reversibility | 5 | Pure functions, no data migration |

Weighted ≈ 4.4 → **Adopt**, one adapter, 4 slices, rollback = revert commit.
