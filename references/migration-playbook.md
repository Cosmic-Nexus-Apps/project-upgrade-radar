# Migration playbook

Every migration in this file is incremental. The point of the seam is that the
old and new paths can run side by side, so a failed slice costs one commit, not
a rewrite.

## Universal sequence

1. Record baseline metrics and commit the lockfile.
2. Add the seam (adapter, interface, flag) with no behavior change. Tests green.
3. Port one slice. Tests first. One commit.
4. Re-measure and compare.
5. Repeat or revert.
6. Delete the old path and the flag only after real usage.

## JavaScript / TypeScript

- **Adapter module** (`lib/date.ts`, `lib/http.ts`) re-exporting the old API,
  implemented with the new library. Callers do not change in slice 1.
- **Codemods** for mechanical renames: `jscodeshift`, `ts-morph`, or a
  throwaway script over `rg` output. Run on one directory, review the diff.
- **Barrel exports** let you swap implementations without touching imports.
- **Bundle budget**: record `du` of the built assets before and after. If the
  new package adds more than the budget allows, lazy-load it or split the
  route.
- **Dual-write/dual-read** for persisted formats: write both, read old, then
  flip the read, then drop the old writer.
- Keep `package.json` ranges pinned during the migration; unpinned ranges turn
  one slice into several surprises.

## React / React Native

- New component behind a prop or feature flag; render both in dev and compare.
- One screen first, the one with the smallest state graph and a test.
- For state libraries: wrap the store behind a hook (`useX`) so components do
  not import the library directly. Swapping the implementation then touches the
  hook only.
- Native module or Expo SDK changes: upgrade one dependency and one platform
  at a time, rebuild both platforms, and check the New Architecture flag
  explicitly.
- Measure list scroll FPS and cold start, not just correctness.

## Python

- Adapter functions plus type hints; keep the old signature, change the body.
- Run `pip-audit` and `pip list --outdated` before choosing the target version.
- Use a constraint file during migration so transitive bumps cannot break the
  slice.
- For framework swaps, route one endpoint at a time behind the existing router.
- Benchmark with the project's own workload, not library benchmarks.

## Rust / C / C++ / WASM

- Wrap the old and new implementation behind one C ABI or trait.
- One call site group per commit; run sanitizers and the existing test suite.
- For WASM, measure binary size and instantiation time, not only throughput.
- Keep the FFI boundary stable so downstream consumers do not rebuild.

## Backend and data

- Never migrate data and code in the same release.
- Expand → migrate → contract: add new column/field, dual-write, backfill in
  batches, switch reads, then remove the old field after a soak period.
- Keep a rollback path that does not require restoring a backup.
- Measure p95 latency and error rate before/after each slice.

## Dependency bumps

- Read the changelog for breaking changes and codemods before bumping.
- One major at a time; unrelated patch bumps may ride along.
- If a bump requires touching more than one subsystem, split it into separate
  PRs so a revert does not drag the others down.
- Do not "bump everything" in one commit: attribution and rollback both die.

## When the honest answer is a rewrite

A rewrite is justified only when the seam itself is the blocker: the framework
no longer runs on the target platform, the data model cannot express the
required state, or maintenance cost exceeds a bounded rebuild. Even then, plan
the rebuild as a strangler: new code serves one route, old code serves the
rest, and both share the same tests and the same database until parity.

State that case explicitly with the evidence, and still give slices.
