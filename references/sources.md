# Sources: find, verify, and retire

The tech radar rots faster than any other part of a skill. Do not hardcode a
list of "the best accounts" and trust it. Keep a method, verify every lead at
the primary source, and let stale sources die.

## Rule zero: the lead is not the evidence

A video, newsletter, tweet or aggregator tells you something *exists*. Only the
primary artifact — repo, release notes, docs, changelog — tells you whether it
is good, licensed, maintained and relevant. Never cite the secondary source as
if it were documentation.

## Layer 1 — What you already depend on

Cheapest upgrades first. For every direct dependency:

- GitHub releases page or the ecosystem registry (`npm view <pkg>`, PyPI,
  crates.io, pub.dev, Maven).
- `CHANGELOG.md`, migration guides, deprecation notices.
- Advisory feeds: GitHub security advisories, OSV (`osv.dev`), `npm audit`,
  `pip-audit`, `cargo audit`.

If a maintained dependency has a newer major version, that is a radar item by
default. Most "new tool" urges disappear here.

## Layer 2 — GitHub discovery

Use topic and recency queries, not "best X 2024" articles:

```
topic:<domain> stars:>300 pushed:>2025-09-01 license:mit
topic:<domain> forks:>100 archived:false
"<problem>" in:readme stars:>200 pushed:>2025-09-01
```

Then open the repo and check, in this order:

1. Last commit and release date.
2. Commit cadence over the last 6 months (steady beats a burst).
3. Contributors: one-person projects are fine if bus-factor is acknowledged.
4. Issues: are recent ones answered? Is the tracker a graveyard?
5. Releases: semantic, documented, or "we ship from main"?
6. License and CLA.
7. Docs and examples that match the current release.
8. Dependents and who uses it in production.
9. Open security advisories.

A repo with 20k stars, no commits in 2 years and unmerged PRs is a museum, not
a candidate.

## Layer 3 — Aggregators and communities

Useful for *discovery only*:

- Awesome-lists for the domain (check the list's own last-update date).
- Hacker News (search, or the monthly "Who is hiring / what are you working
  on" threads), Lobsters, r/programming, r/<framework>.
- Newsletter archives (JavaScript Weekly, React Status, Python Weekly, Rust
  Report, mobile/dev-tool newsletters).
- Conference talk and release-blog feeds of the frameworks you use.
- Short-form video and social accounts that surface tools and workflows.

## Layer 4 — Short-form and social accounts

These surface things days or weeks before they reach a curated list, which is
their value. Their weakness is hype, affiliate links and unreproduced demos.

Handle them like this:

- Search for the account or topic, open the actual post/video, extract the
  named repo or tool.
- Resolve the tool to its repo/docs and run Layer 2 checks. If no primary
  source exists, drop the lead.
- Record the account only as "where I heard about it", with the date.
- Track hit rate per source over time. Promote sources that repeatedly lead to
  maintained, useful tools; drop sources that mostly lead to dead repos.

Never invent account handles, video titles or quotes. If you cannot open the
page, say the source is unverified and exclude it from the verdict.

## Verification checklist (apply to every candidate)

- [ ] Primary URL fetched successfully today; date recorded.
- [ ] Release or commit within 12 months.
- [ ] Issue activity within 90 days, or an explicit maintenance statement.
- [ ] License read, compatible with the project.
- [ ] Security advisories checked.
- [ ] Docs match the current version.
- [ ] Benchmarks or claims reproduced locally or flagged as vendor claims.

## Source hygiene

- Keep a `sources.md` or radar note in the project with each source's last
  verified date.
- Re-verify sources older than 6 months before relying on them.
- Retire sources that stop posting, change focus, or become ad-driven.
- Prefer primary release feeds over any intermediary. They are the only source
  that cannot paraphrase wrong.
