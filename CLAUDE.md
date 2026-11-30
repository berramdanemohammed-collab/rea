# CLAUDE.md

@AGENTS.md

`AGENTS.md` (imported above) holds the binding repository rules: product
authority, architecture, ownership/cleanup, performance and PR readiness. This
file adds a quick reference so you don't have to ask at the start of each
session. If the two ever disagree, `AGENTS.md`, `CONTRIBUTING.md` and
`docs/testing.md` win. Update this file instead of duplicating their prose.

## Toolchain

- Pinned: Node `24.22.1` (`.nvmrc`), npm `11.16.0` (`packageManager`). The
  supported engine range is `^22.23.4 || ^24.22.1 || >=26.12.1`.
- Prefix `PATH="/usr/local/bin:$PATH"` before `node`/`npm` in cloud
  containers. Check `node -v` first: some containers only have Node 22 there.
  That is inside the engine range and is fine for routine work. Report the
  version you used when it isn't the pinned one. Don't install or upgrade
  Node, npm, Java, Ghidra or Homebrew on your own initiative.
- `node_modules/` is not present in a fresh clone. Run `npm ci` before any
  check. It also installs the Husky hooks.

## Commands

| Need                                              | Command                                            |
| ------------------------------------------------- | -------------------------------------------------- |
| Install                                           | `npm ci`                                           |
| Build runtime and packaged skill                  | `npm run build:cached` (`npm run build` forces it) |
| Exact test files (builds only when needed)        | `npm run test:focused -- PATH...`                  |
| Source tests, no build                            | `npm run test:local -- PATH...`                    |
| Tests affected vs `origin/main`                   | `npm run test:changed`                             |
| Typecheck and lint (also the pre-push hook)       | `npm run check:fast`                               |
| Static checks and branch tests                    | `npm run check:changed`                            |
| Before requesting review                          | `npm run check`                                    |
| Contracts or generated metadata changed           | `npm run docs:check`                               |
| Format / lint autofix                             | `npm run format`, `npm run lint:fix`               |
| After a package, lockfile or skill version change | `npm run metadata:generate`, then build            |
| Packaging, setup or distribution changes          | `npm run verify:package` and `npm pack --dry-run`  |
| Full local gate (optional, heavy)                 | `npm run check:pr`                                 |

Default loop for a source edit:
`npm run test:focused -- <changed tests>`, then `npm run check:fast`.
Import-graph selection can miss runtime registration, bridges and generated
data, so name the relevant `tests/boundary/...` or `tests/acceptance/...`
files explicitly.

`verify:*` scripts drive real providers (Hopper, Ghidra, IDA, Frida, browsers
and so on). They usually can't run in a cloud container. Don't claim
real-provider coverage unless you actually ran one.

Never delete `.cache/rea-command-locks/` or glob-clean `/tmp/rea-*` while
commands run.

## Code style

- TypeScript ESM (`"type": "module"`). Format with **oxfmt** (80 columns, no
  import sorting) and lint with **oxlint** using the custom `rea/*` rules in
  `.oxlintrc.json`. Pre-commit runs `lint-staged` on staged files.
- Lint warns above 500 lines per file, 100 lines per function, complexity 20,
  depth 4 and 4 parameters. Split code instead of suppressing these.
- Use `import type` for type-only imports. Model expected failures with the
  tagged error algebra and `Result` (see `src/domain/analysisError*.ts`), not
  thrown exceptions.
- Layering is domain/contracts → provider adapters → application workflows →
  CLI/MCP adapters. `npm run lint` also runs `verify:module-boundaries`.
- Unit tests sit next to the source as `*.test.ts`. Boundary, acceptance,
  process and conformance suites live under `tests/`. For temporary
  directories, use `createTestTempDirectory` from
  `tests/fixtures/temporaryDirectory.ts`. It owns its own cleanup, so don't
  add an `afterEach` removal.
- Edit the authored skill in `.agents/skills/reverse-engineer-anything/`,
  never the generated `skills/`. Never commit `dist/`, `node_modules/`,
  binaries, `docs/public/product-catalog.json` or
  `docs/verification/managed-conformance-*.json`.
- Logs go to stderr. Use `REA_LOG_LEVEL=debug` for diagnostics. stdout carries
  only protocol messages and command results.

## Git and PRs

- Use Conventional Commit subjects (`feat:`, `fix:`, `docs:`, `test:`,
  `refactor:`, `chore:` …). Mark breaking changes with `!` or a
  `BREAKING CHANGE:` footer. Releases are cut by release-please, so don't edit
  `CHANGELOG.md` or bump versions by hand.
- Don't open a PR unless asked. When you do, fill in
  `.github/pull_request_template.md`. Leave the **Author readiness** boxes
  unchecked for the human owner and keep the current draft status.
- In the PR body, list only checks that actually ran and name any unavailable
  coverage, especially real providers.

## Ask before

- New providers, or capabilities that involve target execution, injection,
  mutation or protection recovery. These need a maintainer scope decision
  (`CONTRIBUTING.md#contribution-scope`).
- Adding complexity for a speculative race or security edge case. First
  explain the failure mode, how likely it is and what it costs.
- Changes to installers or `rea setup` that write files or install software.
  Follow `docs/testing.md#checking-installers-and-publisher-downloads`.
