# Hive

Agent-native navigation infrastructure: a semantic graph that AI agents pathfind through, published
to npm as `@thunderbird-dev/hive` with an MCP server as its bin. Not a UI dashboard and not a
chatbot manager. The honeycomb is a data structure agents traverse, not something humans click.
Concept, tool list and API examples are in `README.md`. Keep this file at 60 lines or fewer.

- **Start every session with `docs/STATE.md`.**
- **Shared permissions** are in `.claude/settings.json`. Personal ones go in
  `.claude/settings.local.json`, which is not committed.
- **Wider project notes** (manifest, architecture, session logs) are in the owner's Obsidian
  vault under `Projects/Hive/`, outside this repo. Ask for them if a decision needs history.

## Invariants

- **Edges contain the logic, hexes are just containers.** "When this, do that" lives in
  `edge.when`. The topology is the executable logic: agents pathfind, they do not search.
- **Agents come before humans.** Do not build a React UI in this repo. The human side is the
  separate `galaxy-co-ai/hive-web` repo.
- **Do not over-engineer matching.** The word-overlap scoring plus `CONCEPT_MAP` in
  `src/core/hive.ts` is fine for now.
- **No embeddings or vector search yet.** That is a later optimization.

## Traps

- **Every entry point opens `new Hive("./")`,** so `hexes/` and `journeys.jsonl` resolve against
  the process working directory, not the package. The MCP server run from another project reads
  that project's `hexes/` and creates the folder if it is missing.
- **`hexes/` is tracked and published** (`files` in `package.json`). It holds the 19 engineering
  constitution hexes. `pnpm demo` and `pnpm dev` write four demo hexes into it
  (`customer-data-q4`, `finance-reports`, `data-router`, `salesforce-gateway`) and do not clean
  up. Remove them before committing.
- **`src/populate-constitution.ts` rewrites the 19 shipped hexes** and has no script entry. Run
  it only when the constitution content itself is meant to change.
- **The MCP transport is stdio.** In `src/mcp-server.ts` and anything it imports, log with
  `console.error` only. A `console.log` corrupts the protocol stream.
- **`pnpm mcp` waits on stdin** and never exits by itself. Do not run it in the foreground.
- **ESM with `NodeNext`:** relative imports need the `.js` extension, also in `.ts` files.
- **Invalid hex files are skipped, not fatal.** `src/storage/json-storage.ts` validates each file
  with Zod and logs a rejection to stderr, so a malformed hex silently vanishes from the graph.
- **Journey log write errors are swallowed** on purpose: logging must never break navigation.
- **`hive-web` holds hand copies** of the hexes (its seed route) and of the query logic. A change
  to `hexes/*.json`, `CONCEPT_MAP` or the Hex schema here does not reach it by itself.
- **No tests, no lint.** `pnpm build` (`tsc`, strict) is the only check.
- **Publishing is the owner's call.** `prepublishOnly` builds; never run `pnpm publish` or bump
  the version without being asked.
- **`package.json.tmp` at the root** is tracked by git although `.gitignore` lists it. Leave it
  alone unless asked.
