# AGENTS.md

`@reportportal/agent-js-jest`: a **Jest reporter** that reports runs to ReportPortal via `@reportportal/client-javascript`. Plain CommonJS JS (no build); Node >= 16; Jest.

See `DEV_GUIDE.md` for event flow, item tree, and code patterns.

## Commands

| Task       | Command                                                                                |
| ---------- | -------------------------------------------------------------------------------------- |
| Install    | `npm install`                                                                          |
| Lint       | `npm run lint` (ESLint + Prettier over the repo); fix with `npm run format`            |
| Test       | `npm test`; one file `npx jest __tests__/reporter.spec.js`; one test `-t "<name>"`     |
| Coverage   | `npm run test:coverage` (global 80% threshold: branches, functions, lines, statements) |
| Code graph | `npm run codegraph` (sync), `-- --force` (rebuild)                                     |

CI (`.github/workflows/CI-pipeline.yml`, Node 24): `npm install` → `npm audit --audit-level=high --omit=dev` → lint → test:coverage.

## Rules & gotchas

**Event handlers**

- Push every client `promise` onto `this.promises`; `onRunComplete` awaits them all before `finishLaunch`. Never `await` a client call inline in a handler.
- Never throw from a handler; log the error instead (`promiseErrorHandler`).
- Pair every `startTestItem` with a `finishTestItem` under the right parent `tempId`.

**State & lifecycle**

- Suites and tests are keyed by **code ref** (`getCodeRef(path, title)`) in `tempSuiteIds` / `tempStepIds`; parents are found by code ref, not by object.
- `onTestStart` fires per file and is a no-op on purpose; per-test work happens in `onTestCaseStart` / `onTestCaseResult`.
- `onTestCaseStart` / `onTestCaseResult` are not called for `skipped` / `todo` tests; `onTestResult` starts and finishes those itself.
- Suites of a test file are finished in `onTestResult`, matched by the file's code ref.
- Retries: `tempStepIds` holds a queue of `tempId`s per code ref (a repeat start sets `retry: true`); `_finishStep` takes the oldest.
- A set `launchId` / `RP_LAUNCH_ID` means the launch is joined and never finished here.

**Known traps**

- `ReportingApi` is a global set in the constructor and writes to `this.tempStepId`, so it is **not safe under `test.concurrent`** (documented limitation in `README.md`).
- `tempStepId` is legacy (TODO in the code); prefer `tempStepIds`.
- HTTP, retries, auth, proxy and config validation belong to `@reportportal/client-javascript`, not here.

## Public contract

Users depend on these. Ask before changing any, and update `README.md` in the same change.

- `src/index.js` does `module.exports = JestReportPortal`; users list it in `jest.config.js` `reporters`.
- Options resolve **env var → explicit value** (`getAgentOptions` in `src/utils/objectUtils.js`): `RP_API_KEY`, `RP_ENDPOINT`, `RP_LAUNCH`, `RP_PROJECT_NAME`, `RP_DESCRIPTION`, `RP_ATTRIBUTES` (`key:value,…`), `RP_MODE`, `RP_LAUNCH_ID`. `token` / `RP_TOKEN` still work with a deprecation warning.
- Public API: the global `ReportingApi.attachment(file, description?)`.
- `package.json`: `main: src/index.js`, `files: ["src"]`, `engines.node >=16.x`, scripts.

## Tests

- Jest; specs match `__tests__/*.spec.js`. Every `src/` change comes with a test.
- Reuse `__tests__/mocks/reportportal-client.mock.js` (`RPClient`, `getOptions`) and `__tests__/mocks/data.js` instead of new mocks.
- Never hit a real ReportPortal.

## Code graph

When `codegraph` MCP tools are available (`.codegraph/`, gitignored), prefer `codegraph_explore` before reading or editing symbols and check dependents. If results don't match disk, resync with `npm run codegraph` (`-- --force` to rebuild).

## Boundaries

**Always**

- Run `npm run lint` and `npm test` before calling a change done.
- Update `README.md` when a user-facing option, env var, or default changes.

**Ask first**

- Any [public contract](#public-contract) change.
- Adding, removing, or upgrading a dependency (runtime deps must pass `npm audit`).
- Editing `CHANGELOG.md` ([keepachangelog](https://keepachangelog.com/en/1.1.0/); version and date headings are added at release time) or `VERSION` / `version_fragment`.

**Never**

- Read, print, or commit `.env*` files (ReportPortal credentials).
- Commit `coverage/`, `*.tgz`, or `.codegraph/` data.
- Put contributor notes in `README.md` (published to npm; use `DEV_GUIDE.md`), or run `npm publish`.
- Branch from or target `master`: `develop` is the working branch, `master` the release branch.
