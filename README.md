# refactor-architecture

A Claude Code plugin for safely refactoring large TypeScript/React codebases from monolithic structures into modular, tested, maintainable architecture.

**Structure-preserving migration:** same behavior, better organization, one checkpoint at a time.

## Is this for you?

Use this plugin when your codebase exhibits at least two of:

- A file over 1500 lines that owns multiple domains.
- `as any` casts so common that `tsc --strict` is effectively bypassed.
- Data fetching duplicated across screens with manual `useState` + `useEffect` + `fetch`.
- Realtime subscriptions (Supabase channels, WebSockets, Firestore listeners) inlined in screens.
- One giant "API layer" file everyone imports from.
- Role-based access control enforced inconsistently.
- Zero or near-zero tests.

**Skip this plugin if:**

- Codebase is under ~10k LOC — manual refactoring is faster.
- You want a rewrite, not a refactor — this preserves behavior.
- The monolith is not TS/JS — the re-export pattern depends on ESM.
- You need something shipped this week — budget in weeks, not days.

## What's Inside

### Skill: `/refactor`

8 phases, loaded progressively (only the active phase is in context at once):

| Phase | Goal | Risk |
|-------|------|------|
| **Pre-Flight** | Analyze codebase, score problems, map the monolith | None |
| **Phase 0** | Git cleanup, install state-mgmt + tests, create query key registry | None |
| **Phase 0bis** | Role guards, deep link hardening, navigation boundaries | Low |
| **Phase 0ter** | Test foundation — unit tests, mocks, E2E definitions | None |
| **Phase 1** | State-mgmt pilot, realtime hook extraction, call-site migration | Isolated |
| **Phase 2** | Extract types, kill `as any`, pull hooks + components from god files | Moderate |
| **Phase 3** | Split monolith into domain API modules (with re-exports) | Low |
| **Phase 4** | Migrate all imports from monolith to domain modules | Low |
| **Phase 5** | Strip re-exports, full audit (6 sections), final regression | None |

Every phase has **explicit skip conditions**, a validation gate, a checkpoint tag, and rollback instructions.

**Reference material** (loaded on demand):

- `references/audits.md` — 6 audit scripts for Phase 5.
- `references/pitfalls.md` — dynamic imports, circular deps, mock paths, Unicode regex, realtime cleanup.
- `references/team-coordination.md` — branching strategies for solo / active team / large team.
- `references/db-migrations.md` — expand–migrate–contract for schema changes during a refactor.

### Agent: `code-validator`

Runs after every code change:

- Detects the stack (React Native, Next.js, Vite, plain TS) from `package.json`.
- `npx tsc --noEmit` — type errors.
- Project's lint script (or falls back to eslint / biome).
- Project's test script.
- Static review for refactor-specific hazards: orphaned imports, dynamic imports, circular deps.

Reports with file, line number, and a specific fix for each issue. `model: sonnet` for speed.

## Install

```bash
claude plugin add /path/to/refactor-architecture
```

Or clone and add locally:

```bash
git clone https://github.com/AMOSKILL45/refactor-architecture.git
claude plugin add ./refactor-architecture
```

## Usage

In Claude Code:

```
/refactor
```

Claude will:

1. Analyze the codebase and present a scorecard.
2. Apply the decision tree to recommend which phases to run / skip.
3. Ask for approval before starting.
4. Execute each phase with validation at every step.
5. Present a final audit report with grades (A–D per section).

## Philosophy

> Write tests BEFORE refactoring and keep them green. One chunk at a time. Don't change behavior — only clean up.

This is not a rewrite. The methodology is designed so you can stop at any phase checkpoint and still have a working, improved codebase.

## Reference Project Results

These numbers are from **one specific project** — a React Native + Expo + Supabase app (87 PRs over several weeks). Your codebase is different; your numbers will differ. They're here to show the method works, not as a promise.

| Metric | Before | After |
|--------|--------|-------|
| Monolith file | 2,461 lines | 27 lines |
| Largest screen | 1,487 lines | 433 lines |
| `as any` casts (worst file) | 74 | 3 |
| Test count | 0 | 88 |
| Domain API modules | 0 | 11 |
| Realtime hooks | 0 | 7 |
| Query hooks | 0 | 3 |
| Role-guarded screens | 0 | 16 |

## License

MIT
