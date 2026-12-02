# CLAUDE.md

Demo repo for "AI-Readable Specs, Contracts & Decisions". Online current-account opening for a retail
bank (OCA-1). Node 22, TypeScript run with `tsx`, vitest. No database, no server.

- The business brief is `brief/OCA-1-brief.md`. Never edit anything in `brief/`.
- Work on one task card at a time. Run `npm run task -- <id>` first; change only the files in its `scope:`.
- Before you finish: `npm test` and `npm run scope` must pass.
- Fraud, compliance, PEP and KYC-review outcomes are human decisions. Send them to the matching
  `PENDING_*` status; never pick a default.
- If the brief doesn't answer a question, stop and ask. Don't guess.
- Amounts are integers in paise. Imports use `.js` suffixes.

## Commands

- `npm test` runs vitest; one file: `npx vitest run tests/start.test.ts`; one test: `npx vitest run -t "resumes the open application"`.
- `npm run typecheck` runs `tsc --noEmit`.
- `npm run task -- T-101` sets the current task (writes `.current-task`, gitignored).
- `npm run scope` checks the diff against the current card: every file in `scope:`, at most `max_prod_files`
  files under `src/`, at most `max_changed_lines`, and no change to `brief/`.
- `npm run context -- <T-id|all>` estimates tokens read against `.context-budget`; `npm run doctor` checks setup.

## Architecture

- `src/onboarding/` has one module per concern (start/duplicates, eligibility, kyc, screening, funding).
  Shared types, including the `ApplicationStatus` union and the `ApplicationStore` interface, are in `types.ts`.
- `src/fakes/` has in-memory eKYC, sanctions list and application store. There is no network or database.
- `tasks/T-10x.md` cards (front matter: `scope`, `reads`, `max_prod_files`, `max_changed_lines`) are the unit of work.
  Read a card's `reads:` files, not the whole repo; `src/fakes/sanctions-list.json` alone is about 20k tokens.
- `.claude/hooks/task-scope.mjs` is a PreToolUse hook that blocks Edit/Write outside the current card's scope
  (exit 2). `.claude/settings.json` also denies `git push`, reading `.env*`, and editing `brief/`.
- Subagents: `spec-reviewer` (read-only, one brief section) and `implementer` (one card, tests first).
- Demo branches (`demo/after-T-101`, `demo/scope-breach`, `demo/too-big`) are prepared fixtures; don't merge them to main.
