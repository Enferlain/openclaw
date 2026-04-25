# FORK_CHANGELOG.md

Local changelog for this fork.

Use this file for things that matter to us locally:

- fork-only patches
- upstream pulls/rebases that affect local work
- local conventions or workflow decisions
- temporary carry patches we may want to upstream later

Keep it short and practical. This is not a copy of upstream `CHANGELOG.md`.

## Entry Template

```md
## YYYY-MM-DD

- Area: short label
- Change: what we changed locally
- Why: why we carry it
- Follow-up: optional next step, owner, or risk
```

## 2026-04-26

- Area: memory
- Change: Create the parent `memory/` directory before sandboxed append-only writes to daily memory files, with regression coverage for the missing-directory case.
- Why: Prevents sandbox write failures like `can't cd to /workspace/memory` when the daily memory folder has not been created yet.
- Follow-up: Keep this until upstream has an equivalent fix and the sandbox memory write path stays green after rebases.

## 2026-04-22

- Area: sync
- Change: Fast-forwarded `local-main` to `origin/main` and restored the two staged local fork changes cleanly afterward.
- Why: Keeps the fork current without losing local carry work in `src/agents/pi-tools.read.ts` and `src/agents/pi-embedded-runner/run/attempt.memory-flush-forwarding.test.ts`.
- Follow-up: Add future fork-only patches here as they happen so rebases and cleanups are easier to reason about.

# FORK_CHANGELOG.md

Local changelog for this fork.

Use this file for things that matter to us locally:

- fork-only patches
- upstream pulls/rebases that affect local work
- local conventions or workflow decisions
- temporary carry patches we may want to upstream later

Keep it short and practical. This is not a copy of upstream `CHANGELOG.md`.

## Entry Template

```md
## YYYY-MM-DD

- Area: short label
- Change: what we changed locally
- Why: why we carry it
- Follow-up: optional next step, owner, or risk
```

## 2026-04-26

- Area: memory
- Change: Create the parent `memory/` directory before sandboxed append-only writes to daily memory files, with regression coverage for the missing-directory case.
- Why: Prevents sandbox write failures like `can't cd to /workspace/memory` when the daily memory folder has not been created yet.
- Follow-up: Keep this until upstream has an equivalent fix and the sandbox memory write path stays green after rebases.

## 2026-04-26

- Area: launcher
- Change: Teach `scripts/run-node.mjs` to reuse builds for the same unchanged dirty watched tree by storing a dirty-tree signature in `dist/.buildstamp`, with regression tests for the repeated-launch case.
- Why: Stops `pnpm openclaw ...` from rebuilding on every launch just because the repo has local carry patches, while still rebuilding when those dirty source files actually change.
- Follow-up: Re-check after upstream launcher changes; if upstream adopts a cleaner dirty-tree reuse strategy, drop this carry patch.

## 2026-04-22

- Area: sync
- Change: Fast-forwarded `local-main` to `origin/main` and restored the two staged local fork changes cleanly afterward.
- Why: Keeps the fork current without losing local carry work in `src/agents/pi-tools.read.ts` and `src/agents/pi-embedded-runner/run/attempt.memory-flush-forwarding.test.ts`.
- Follow-up: Add future fork-only patches here as they happen so rebases and cleanups are easier to reason about.
