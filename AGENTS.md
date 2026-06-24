# AGENTS.md

## Cursor Cloud specific instructions

This repo is the **Angular CLI** monorepo (`angular-cli` v1.0.0-beta.24) — the `ng`
command-line tool. It is a developer CLI/library: there is **no long-running server,
database, or web UI** for the repo itself. "Running the app" means running `./bin/ng`.

### Node version (critical, non-obvious)
- The project targets an old toolchain. Use **Node 6.9.5** (managed via `nvm`).
- Do **not** use a newer Node 6 minor such as 6.17.1: requiring `mock-fs@3.10.0`
  (its newest shim is `fs-6.3.0.js`) monkeypatches `fs.readFileSync` and crashes on
  6.17.x with `TypeError: Cannot read property 'isFile' of undefined`, which breaks
  the whole test runner (`tests/runner`, `scripts/run-packages-spec.js`) at load time.
  Node 6.9.5 is what the test suite is happy with.
- The login shell is configured (`~/.bashrc`) to `nvm use 6.9.5` and prepend its bin
  to `PATH` ahead of the sandbox's default Node (`/exec-daemon/node`, v22). New `bash -l`
  shells therefore already have `node -v` = `v6.9.5`. If a non-login shell shows v22,
  run `nvm use 6.9.5` (and ensure its bin is first on PATH).

### Dependencies
- Installed with **yarn** (`yarn` is installed globally under Node 6.9.5), not npm.
  npm 3 (bundled with Node 6) fails on this filesystem with
  `ENOTDIR ... .staging/@types/minimatch.../package.json` (fuse-overlayfs + npm3 flat
  staging bug). The startup update script runs:
  `yarn install --pure-lockfile --ignore-optional --ignore-engines --non-interactive`.
  `--pure-lockfile` avoids rewriting `yarn.lock` (a plain `yarn install` rewrites it
  heavily because the committed lockfile predates yarn 1.22); `--ignore-engines` is
  needed because some transitive deps declare `node >= 10`.

### Commands (run from repo root, with Node 6.9.5 active)
- Lint: `npm run lint` (eslint + tslint).
- Build: `npm run build` (the canonical publish build → `dist/`).
  Note: `npm run build:packages` is **broken** (its `for PKG in packages/*` glob does
  not descend into the scoped `@angular-cli`/`@ngtools` dirs); use `npm run build`.
- Test: `npm test` (= `test:packages` Jasmine + `test:cli` Mocha + `test:deps`).
  ~123 CLI tests pass. The `-c` flag means it continues through failures, so check the
  full output, not just the exit summary.
- Browser e2e (`npm run e2e`, `tests/e2e_runner.js`) is **not** part of basic setup:
  it scaffolds real apps and runs Karma/Protractor in Chrome + Xvfb and needs network.

### Running the CLI (the "app")
- `node bin/ng --version` / `node bin/ng --help` — runs from TS source via
  `lib/bootstrap-local` (no build step needed).
- Scaffold: `node bin/ng new my-app --skip-npm --skip-git`.
- `ng generate`/`ng build`/`ng serve` must be run **inside a generated project** and
  require that project's `node_modules` to exist (the command guard only checks that a
  `node_modules` dir is present — `mkdir node_modules` is enough to unblock `ng generate`
  in a `--skip-npm` project; real builds/serve need the project's deps installed).
