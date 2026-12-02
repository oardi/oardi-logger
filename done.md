# Done

- [x] Add `Logger.isEnabled(level)` to check global and level settings before expensive work.

## Repository maintenance

- [x] Add implementation guidelines for correctness, reuse, and meaningful comments (`4f6893f`).
- [x] Create `todo.md` to track proposed Logger enhancements (`e573290`).

## v0.4.0

- [x] Add `Logger.setLevels()` to filter listener and console output. Enable all
      levels by default and suppress all output with an empty selection.
- [x] Preserve the level selection when toggling `Logger.setEnabled()` and keep
      once-listeners registered when a message is filtered out.
- [x] Verify that the packed package shares level settings between ESM and CommonJS.

## v0.3.0

- [x] Remove once-listeners before invoking them so recursive logging cannot
      call them again.
- [x] Add regression coverage for listener errors, repeated unsubscribe,
      clearing listeners, re-enabling logging, and listener changes during dispatch.

## v0.2.0

- [x] Rename the package from `@oardi/ts-logger` to `@oardi/logger` and the
      repository from `oardi-ts-logger` to `oardi-logger`.

## v0.1.0

- [x] Extract `Logger`, `LoggerType`, `LoggerPayload`, and `LoggerListener` from
      `@oardi/ts-utils` while preserving logging behavior.
- [x] Provide ESM, CommonJS, and TypeScript entry points with shared logger
      state and no runtime dependencies.
- [x] Support installs from a GitHub tag or commit with a build in `prepare`.
- [x] Set up behavior tests, type contracts, packed-consumer checks,
      formatting, and CI.
