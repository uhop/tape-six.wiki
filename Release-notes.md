# The current version: 1.x

- 1.7.7 _Bug fix: `tape6-server` now normalizes paths to Posix format for web clients on Windows. Documented `--flags=FO` option form._
- 1.7.6 _Bug fix: `processArgs` now stores option values under canonical names instead of alias names. Removed dead code in `processArgs`. Added missing `TAPE6_MIN` to `TESTING.md`._
- 1.7.5 _Refactored CLI runners to use shared initialization from `config.js`. Added `--info` option to print current configuration without running tests. Renamed `dontCaptureConsole` to `noConsoleCapture`. Flags are now written back to the environment for worker processes._
- 1.7.4 _Bug fixes: uncaught exception handlers now terminate the process immediately, added `suppressStopTest` to reporter `report()` methods, `EventServer` suppresses `StopTest` when replaying retained events, removed dead code in TestWorkers._
- 1.7.3 _Bug fixes: corrected bail-out event mapping in reporters, fixed Deno worker env var name, fixed BypassReporter abort delegation, added missing `type: 'assert'` to exception reports, corrected default messages for deep loose equality asserts. Documentation: corrected and expanded wiki, README, and LLM docs. Removed dead code in MinReporter._
- 1.7.2 _Minor internal refactoring and fixes._
- 1.7.1 _Added AI support, added timeout to start test runners, fixed some bugs in the sequential test runner._
- 1.7.0 _New features: after/before hooks for tests, aliases for `suite()`, `describe()`, `it()`, `tape6-seq` &mdash; an in-process sequential test runner. Improvements: stricter monochrome detection, refactoring, bugfixes, updated dev dependencies and the documentation._
- 1.6.0 _New features: support for `AssertionError` and 3rd-party assertion libraries based on it like `node:assert` and `chai`, support for `console.assert()`, support for `signal` to cancel asynchronous operations, tests wait for embedded tests, improved reporting of errors, updated dev dependencies._
- 1.5.1 _Better support for stopping parallel tests, better support for "failed to load" errors._
- 1.5.0 _Internal refactoring (moved state to reporters), added type identification of values in the DOM and TTY reporters, multiple minor fixes._
- 1.4.5 _Internal: added flags support for custom test runners._
- 1.4.4 _Refreshed the lock file._
- 1.4.3 _Updated dev dependencies + a minor bugfix._
- 1.4.2 _Improved documentation._
- 1.4.1 _Added browser automation support._
- 1.4.0 _Added a high-level helper `OK()` for evaluating simple expressions._
- 1.3.5 _Minor improvements, better docs._
- 1.3.4 _Minor bugfixes and improvements._
- 1.3.3 _Added a way to hide console/streams output, better support for file tests, better TTY formatting._
- 1.3.2 _Internal refactoring (capture console calls), updated dependencies._
- 1.3.1 _Bugfix for web browser using JSONL reporter._
- 1.3.0 _Bugfixes, updated dependencies, new feature: proxied console calls._
- 1.2.0 _Updated dependencies + added an optional prefix for JSON lines._
- 1.1.2 _Updated dependencies._
- 1.1.1 _Technical re-release with the missing `index.d.ts` file._
- 1.1.0 _Added TypeScript support._
- 1.0.4 _Bugfix for platform-specific tests, old platforms, minor updates to accommodate Deno 2, updated dev deps._
- 1.0.3 _Minor update to accommodate changes in Bun and updated dev deps._
- 1.0.2 _Bugfix for Deno using the JSONL reporter._
- 1.0.1 _Technical release: added more links._
- 1.0.0 _The first official release._

# 0.x releases

- 0.12.3 _Technical release: exposed internal classes for external utilities._
- 0.12.2 _Fixed a minor serialization issue._
- 0.12.1 _Minor Deno-related refactoring, fixed the way tests are triggered._
- 0.12.0 _Removed data to avoid serializing non-serializable objects._
- 0.11.0 _Minor improvements to the server: temporary redirects, a hyperlink to the web app._
- 0.10.0 _Refactored test runners, refactored stopping tests on failure, added JSONL reporter, fixed bugs._
- 0.9.6 _Updated deps._
- 0.9.5 _Updated the lock file._
- 0.9.4 _Updated deps. Added test runners for Bun and Deno._
- 0.9.3 _Made TTY reporter work with non-TTY streams._
- 0.9.2 _Fixed Windows runner._
- 0.9.1 _More updates related to renaming `tape6` &rArr; `tape-six`._
- 0.9.0 _Initial release._
