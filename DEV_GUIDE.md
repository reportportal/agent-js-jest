# Dev Guide

Internal notes for contributors. This content is intentionally kept out of
README.md, which is published to package registries.

## Architecture

### Event flow

| Jest event         | Handler                       | ReportPortal effect                                                                                  |
| ------------------ | ----------------------------- | ---------------------------------------------------------------------------------------------------- |
| constructor        | `JestReportPortal`            | resolve options, create `RPClient`, set `global.ReportingApi`                                        |
| `onRunStart`       | `onRunStart`                  | `startLaunch` (joins when `launchId` is set); `tempLaunchId`                                         |
| `onTestStart`      | `onTestStart`                 | none: fires per file, can't be used for suites                                                       |
| `onTestCaseStart`  | `_startSuites` + `_startStep` | `startTestItem(SUITE)` for each missing ancestor, then `startTestItem(STEP)`                         |
| `onTestCaseResult` | `_finishStep`                 | `finishTestItem` PASSED / FAILED (error log + description) / SKIPPED                                 |
| `onTestResult`     | `onTestResult`                | start + finish `skipped` tests (no case events for them); `_finishSuite` for every suite of the file |
| `onRunComplete`    | `onRunComplete`               | await `this.promises`; `finishLaunch` unless `launchId` is set                                       |

### Item tree

```text
Launch  "Test launch name"                  startLaunch, or joined via launchId / RP_LAUNCH_ID
└─ Suite "describe A"                       SUITE; codeRef = <file path>/describe A
   └─ Suite "describe B"                    SUITE; parent found by the parent's codeRef
      └─ Step "does a thing"                STEP; retry: true when the codeRef was started before
                                            failed: ERROR log + description with the last error
```

### Patterns in the code

- **Code-ref keys.** `getCodeRef(testPath, title)` (`src/utils/objectUtils.js`) builds `relative/dir/file.spec.js/A/B`; `tempSuiteIds` and `tempStepIds` are keyed by it, so the tree is rebuilt from Jest's `ancestorTitles`.
- **Lazy suites.** `_startSuites` reduces `ancestorTitles` into nested code refs and starts only the suites not in `tempSuiteIds`.
- **Promise list.** Every client call pushes its `promise` onto `this.promises` and goes through `promiseErrorHandler`; `onRunComplete` awaits the list.
- **`ReportingApi` global.** `src/reportingApi.js` wraps the reporter and calls `_sendLog` with the current `tempStepId`.
- **Options.** `src/utils/getOptions.js` merges reporter options with Jest JUnit-style env vars; `getAgentOptions` then applies `RP_*` env vars over them.
- **Files.** `src/reporter.js` (all handlers and state), `src/reportingApi.js`, `src/utils/objectUtils.js` (payloads, code refs, agent info), `src/utils/getOptions.js`, `src/constants/index.js`, `src/index.js`.

### Where to look

| Symptom                                         | Look here first                                                        |
| ----------------------------------------------- | ---------------------------------------------------------------------- |
| Suite tree nested wrong                         | `_startSuites` parent walking, `getCodeRef`                            |
| Failure message not attached                    | `_finishFailedStep`, `extendTestDescriptionWithLastError`              |
| Skipped / `todo` tests missing                  | `onTestResult` skipped branch                                          |
| `test.concurrent` tests interleave or lose logs | known limitation (README): `ReportingApi` uses the shared `tempStepId` |
| File attachment not landing                     | `_sendLog` file handling, log level                                    |
| Retried test shows as a new item                | `_startStep` `retry` flag, `tempStepIds` queue                         |

## Code knowledge graph

This repo carries a local **code knowledge graph** ([colbymchenry/codegraph](https://github.com/colbymchenry/codegraph))
that the ReportPortal AI agents (and your own tooling) use to resolve symbols and
references without scanning raw files.

```bash
npm run codegraph             # build it the first time, fast incremental sync after
npm run codegraph -- --force  # rebuild from scratch
```

The graph lives in `.codegraph/codegraph.db` — it is **gitignored and local to your
machine** (only `.codegraph/.gitignore` is committed). It is a pure derivative of the
source, so regenerate it any time. The engine is fetched on demand via `npx`, so there
is no added project dependency.
