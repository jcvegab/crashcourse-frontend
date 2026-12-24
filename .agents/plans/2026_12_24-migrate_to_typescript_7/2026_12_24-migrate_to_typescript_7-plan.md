---
name: "2026_12_24-migrate_to_typescript_7"
description: "Upgrade type checking from TypeScript 6.0.3 to 7.1.2"
created_at: "2026-12-24T23:49:08Z"

created_by:
  tool: "Claude Code"
  model:
    name: "Claude Sonnet"
    version: "5.6"
    reasoning_effort: "high"
---

# Migrate to TypeScript 7

## Goal

Move type checking from TypeScript 6.0.3 to 7.1.2 without changing app behavior.

## Context

- [package.json](../../../package.json) and [package-lock.json](../../../package-lock.json)
- [tsconfig.json](../../../tsconfig.json): TypeScript 7 rejects `target: es5`, `baseUrl` and `paths` entries without `./`.
- [next.config.js](../../../next.config.js): no change, Next.js 16.5.3 already type checks through the `tsc` CLI.
- [AGENTS.md](../../../AGENTS.md) and [docs/code-conventions.md](../../../docs/code-conventions.md)
- TypeScript 7 does not load tsserver plugins, so the `next` editor plugin stops applying in VS Code when TypeScript 7 is enabled there.

## Phases

### Phase 1: Make the config TypeScript 7 ready

Drop the options TypeScript 7 removed while still on TypeScript 6.

- [x] Remove `baseUrl` and `ignoreDeprecations`, and prefix every `paths` target with `./`.
- [x] Change `target` from `es5` to `ES2017`.
- [x] Verify the changes in terms of typechecking, linting and tests using the project's verification command. Fix issues if any.
- [ ] STOP. Present the changes to the user for review and suggest commit messages. Do NOT proceed to the next phase until the user explicitly asks.

### Phase 2: Upgrade to TypeScript 7

Install TypeScript 7 and confirm it checks the project.

- [x] Set `typescript` to `^7.1.2` and update the lockfile.
- [x] Confirm `tsc -v` shows 7.x and a deliberate type error still fails `typecheck`.
- [x] Verify the changes in terms of typechecking, linting and tests using the project's verification command. Fix issues if any.
- [ ] STOP. Present the changes to the user for review and suggest commit messages. Do NOT proceed to the next phase until the user explicitly asks.

## Next step

Open a pull request for review.

Solid upgrade supported by 🐢 💨 (Turbotuga™, [Codely](https://codely.com)'s mascot).
