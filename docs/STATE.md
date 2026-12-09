# STATE

Verified: 2026-12-08 (read `git log --oneline -25` on `origin/main` at `e724d1d`, `gh pr list -R
galaxy-co-ai/hive-mcp --state all`, `package.json` and every file under `src/`. Nothing was run:
no build, no demo, no check of the npm registry.)

## Next action

Not known from the repo. The old `CLAUDE.md` named "build the MCP server" as the next step, and
that is done: `src/mcp-server.ts` is on `main` since `bf19e28` (2026-02-06). No plan or task file
exists here. The owner's notes are in the Obsidian vault under `Projects/Hive/`; ask the owner
before starting feature work.

## In flight

| Item | State | Evidence |
| ---- | ----- | -------- |
| Open pull requests | None. The repo has never had a pull request | `gh pr list --state all` returns nothing |
| Feature work | Idle since 2026-02-06 (`2b65fba`, publish to npm as `@thunderbird-dev/hive`) | `git log` |
| Housekeeping | MIT license added 2026-12-01 | `e724d1d` |

## What exists on `main`

- Core graph (`src/core/`): query, enter, nextSteps, traverse, deposit, createHex, listHexes,
  deleteHex, journey log.
- JSON file storage with Zod validation (`src/storage/json-storage.ts`).
- MCP server with eight tools: the seven in the old plan plus `hive_journey_log`.
- 19 engineering constitution hexes in `hexes/`, written by `src/populate-constitution.ts`.
- `package.json` is at version 0.1.0. Whether that version is the one on npm was not checked.

## Known gaps (verified in code, not scheduled)

- No tests and no lint script.
- `package.json.tmp` is tracked by git (added in `bf19e28`) and also listed in `.gitignore`. It
  holds only a pnpm `onlyBuiltDependencies` setting. Left as is on purpose in this pass.
- `README.md` documents `npx @thunderbird-dev/hive`, which serves the `hexes/` folder of the
  directory it is started in, not the hexes shipped in the package (see the trap in `CLAUDE.md`).

## Do not touch

- `hexes/*.json`: shipped content. Change only when the constitution is meant to change.
- `package.json.tmp`: leave until the owner decides.
