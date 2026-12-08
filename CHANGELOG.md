
## [5.3.1] - 2026-12-08
### Security
- Addressed [CVE-2026-111755](https://www.cve.org/CVERecord?id=CVE-2026-111755), [CVE-2026-111756](https://www.cve.org/CVERecord?id=CVE-2026-111756), [CVE-2026-116689](https://www.cve.org/CVERecord?id=CVE-2026-116689).
### Changed
- `@reportportal/client-javascript` bumped to version `5.6.1`.

## [5.3.0] - 2026-09-15
### Security
- Addressed [CVE-2026-13149](https://www.cve.org/CVERecord?id=CVE-2026-13149), [CVE-2026-14257](https://www.cve.org/CVERecord?id=CVE-2026-14257), [CVE-2026-67312](https://www.cve.org/CVERecord?id=CVE-2026-67312), [CVE-2026-67313](https://www.cve.org/CVERecord?id=CVE-2026-67313), [CVE-2026-67314](https://www.cve.org/CVERecord?id=CVE-2026-67314), [CVE-2026-67315](https://www.cve.org/CVERecord?id=CVE-2026-67315), [CVE-2026-67316](https://www.cve.org/CVERecord?id=CVE-2026-67316), [CVE-2026-67317](https://www.cve.org/CVERecord?id=CVE-2026-67317), [CVE-2026-67318](https://www.cve.org/CVERecord?id=CVE-2026-67318), [CVE-2026-67319](https://www.cve.org/CVERecord?id=CVE-2026-67319), [CVE-2026-67320](https://www.cve.org/CVERecord?id=CVE-2026-67320), [CVE-2026-67321](https://www.cve.org/CVERecord?id=CVE-2026-67321), [CVE-2026-69152](https://www.cve.org/CVERecord?id=CVE-2026-69152).
### Changed
- **Breaking change** Drop support of Node.js 14. The version [5.2.2](https://github.com/reportportal/agent-js-jest/releases/tag/v5.2.2) is the latest that supports it. The minimum supported Node.js version is now 16.0.0.
- `@reportportal/client-javascript` bumped to version `5.6.0`.

## [5.2.2] - 2026-06-12
### Security
- Addressed [CVE-2025-64718](https://www.cve.org/CVERecord?id=CVE-2025-64718), [CVE-2025-69873](https://www.cve.org/CVERecord?id=CVE-2025-69873), [CVE-2026-26996](https://www.cve.org/CVERecord?id=CVE-2026-26996), [CVE-2026-27903](https://www.cve.org/CVERecord?id=CVE-2026-27903), [CVE-2026-27904](https://www.cve.org/CVERecord?id=CVE-2026-27904), [CVE-2026-32141](https://www.cve.org/CVERecord?id=CVE-2026-32141), [CVE-2026-33228](https://www.cve.org/CVERecord?id=CVE-2026-33228), [CVE-2026-33671](https://www.cve.org/CVERecord?id=CVE-2026-33671), [CVE-2026-33672](https://www.cve.org/CVERecord?id=CVE-2026-33672), [CVE-2026-33750](https://www.cve.org/CVERecord?id=CVE-2026-33750), [CVE-2026-45149](https://www.cve.org/CVERecord?id=CVE-2026-45149).
### Changed
- `@reportportal/client-javascript` bumped to version `5.5.11`.
### Added
- Google Analytics improvements.

## [5.2.1] - 2025-10-21
### Added
- OAuth 2.0 Password Grant authentication, check [Authentication Options](https://github.com/reportportal/agent-js-jest?tab=readme-ov-file#authentication-options) for more details.
### Changed
- `@reportportal/client-javascript` bumped to version `5.4.3`.

## [5.2.0] - 2025-10-09
### Added
- Allow configuring the HTTP retry strategy via `restClientConfig.retry` and tune the [default policy](https://github.com/reportportal/client-javascript?tab=readme-ov-file#retry-configuration).
- New `launchUuidPrintOutput` types introduced: 'FILE', 'ENVIRONMENT'.
### Changed
- **Breaking change** Drop support of Node.js 12. The version [5.1.3](https://github.com/reportportal/agent-js-jest/releases/tag/v5.1.3) is the latest that supports it.
- `@reportportal/client-javascript` bumped to version `5.4.2`.
### Security
- Updated versions of vulnerable packages (brace-expansion, axios, form-data).
### Deprecated
- Node.js 14 usage. This minor version is the latest that supports Node.js 14.

## [5.1.3] - 2025-04-11
### Fixed
- Fix test name collisions. Resolves [#153](https://github.com/reportportal/agent-js-jest/issues/153), [#155](https://github.com/reportportal/agent-js-jest/issues/155), [#147](https://github.com/reportportal/agent-js-jest/issues/147).
- `ReportingApi.attachment` error with `sendLog` method.

## [5.1.2] - 2025-01-30
### Fixed
- Issues with duplication and finishing of suites while running tests in parallel. Resolves [#153](https://github.com/reportportal/agent-js-jest/issues/153), [#155](https://github.com/reportportal/agent-js-jest/issues/155), [#147](https://github.com/reportportal/agent-js-jest/issues/147).

## [5.1.1] - 2024-11-01
### Fixed
- Race condition when many suites run in parallel. Resolves [#147](https://github.com/reportportal/agent-js-jest/issues/147). Thanks to [@tristanzander](https://github.com/tristanzander).

## [5.1.0] - 2024-07-11
### Added
- `ReportingApi` with `attachment` method support. Resolves [#122](https://github.com/reportportal/agent-js-jest/issues/122).
- `extendTestDescriptionWithLastError` config option to extend test description with last error message. Resolves [#136](https://github.com/reportportal/agent-js-jest/issues/136). Thanks to [artsiomBandarenka](https://github.com/artsiomBandarenka).
### Changed
- **Breaking change** Drop support of Node.js 10. The version [5.0.8](https://github.com/reportportal/agent-js-jest/releases/tag/v5.0.8) is the latest that supports it.
- `@reportportal/client-javascript` bumped to version `5.1.4`.
### Security
- Updated versions of vulnerable packages (braces).
### Deprecated
- Node.js 12 usage. This minor version is the latest that supports Node.js 12.
- `token` config option. Use `apiKey` instead.

## [5.0.8] - 2024-01-19
### Deprecated
- Node.js 10 usage. This version is the latest that supports Node.js 10.

## [5.0.7] - 2023-11-20
### Fixed
- `isLaunchMergeRequired` option from `client-javascript` missed.
### Changed
- `@reportportal/client-javascript` bumped to version `5.0.15`. `launchUuidPrint` and `launchUuidPrintOutput` configuration options introduced.
- Readme file updated.
- Logging link to the launch on its finish now available by default. `logLaunchLink` option is removed from the config.
### Security
- Updated versions of vulnerable packages (@babel/traverse).

## [5.0.6] - 2023-07-18
### Changed
- `token` configuration option was renamed to `apiKey` to maintain common convention.
- `@reportportal/client-javascript` bumped to version `5.0.12`.
- Readme file updated.

## [5.0.5] - 2023-03-16
### Added
- `RP_DESCRIPTION` & `RP.MODE` env variables support. Thanks to [Jonathan Carvalheiro](https://github.com/Jonathan-Carvalheiro)
### Fixed
- Log messages in RP shown without ANSI characters

## [5.0.4] - 2022-05-30
### Added
- Possibility to provide endpoint url via `RP_ENDPOINT` environment variable
- New [option](./README.md#loglaunchlink-flag) `logLaunchLink` to print launch url in console
### Fixed
- The duration of tests and suites is now displayed correctly
- The reporter will now wait for a report on all tests
- Security vulnerabilities
- Tests without describe block causes error [#82](https://github.com/reportportal/agent-js-jest/issues/82)
### Changed
- Package size reduced

## [5.0.3] - 2021-06-23
### Fixed
- Nested describe blocks are not visible in report
### Updated
- `@reportportal/client-javascript` version to the latest
### Added
- `restClientConfig` configuration property support (more details in [client-javascript](https://github.com/reportportal/client-javascript))

## [5.0.2] - 2021-02-09
### Added
- Debug flag, launch mode configuration properties
### Fixed
- Doesn't start a suite if test has no describe
- Vulnerable dependencies (lodash)

## [5.0.1] - 2020-06-12
### Changed
- Packages publishing workflow improved

## [5.0.0] - 2020-06-11
### Added
- Full compatibility with ReportPortal version 5.* (see [reportportal releases](https://github.com/reportportal/reportportal/releases))
### Deprecated
- Previous package version (`@reportportal/reportportal-agent-jest`) will no longer supported by reportportal.io
