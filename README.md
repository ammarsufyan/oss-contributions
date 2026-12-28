# oss-contributions

My pull requests to open source projects. Status as of 2026-12-28.

| Project | Pull request | Opened | Status |
| --- | --- | --- | --- |
| [react/react](https://github.com/react/react) | [#38980](https://github.com/react/react/pull/38980) Resolve function declaration names in the parent scope | 2026-12-28 | Open, waiting for review |
| [callstack/agent-device](https://github.com/callstack/agent-device) | [#6090](https://github.com/callstack/agent-device/pull/6090) Keep a shut-down simulator off on close | 2026-12-28 | Open, maintainer asked for no more changes, waiting for CI |
| [wakatime/wakatime-cli](https://github.com/wakatime/wakatime-cli) | [#1678](https://github.com/wakatime/wakatime-cli/pull/1678) Skip oversized Antigravity SQLite rows | 2026-11-25 | Open, review changes made, waiting for re-review |
| [wakatime/antigravity-wakatime](https://github.com/wakatime/antigravity-wakatime) | [#8](https://github.com/wakatime/antigravity-wakatime/pull/8) Fix Windows hook command execution | 2026-11-25 | Open, review changes made, waiting for re-review |

## react/react

### [#38980](https://github.com/react/react/pull/38980) Resolve function declaration names in the parent scope

- **Problem:** React Compiler failed with `Expected value kind to be initialized` when a nested function declaration had a param or local with the same name as the function. Reported in [#37394](https://github.com/react/react/issues/37394).
- **Cause:** the compiler looked up the function's name from the function's own scope, so it found the param or local instead of the function.
- **Fix:** the TypeScript compiler looks the name up in the parent scope. The Rust port had a helper that copied the old behavior, so I removed it.
- **Result:** all 1873 compiler fixtures pass on both the TypeScript and Rust versions, including two new ones.
- **Credit:** this continues [#37401](https://github.com/react/react/pull/37401) by bestmaa, which found the same cause and was closed by the stale bot without a review.

## callstack/agent-device

### [#6090](https://github.com/callstack/agent-device/pull/6090) Keep a shut-down simulator off on close

- **Problem:** closing a session on an iOS simulator that was already shut down booted the simulator again. If the simulator had been seen running in the last 5 seconds, the close failed and the session stayed open. Reported in [pingdotgg/t3code#66041](https://github.com/pingdotgg/t3code/issues/66041).
- **Cause:** `closeIosApp` made sure the simulator was booted before it terminated the app.
- **Fix:** close never boots a simulator. It terminates the app first and reads the simulator state only if that fails. A simulator that is off or shutting down counts as closed. Opening an app still boots it.
- **Result:** on an iOS 27.3 simulator, close went from 9.0 s with the simulator running again to 1.1 s with the simulator still off.
- **Review:** the maintainer agreed with the fix and asked that close never boot a simulator, even when its state cannot be read. I pushed that change and merged `main` on 2026-12-28. The maintainer then confirmed that nothing else needs to change. CI still needs a maintainer's approval to run.

## wakatime/wakatime-cli

### [#1678](https://github.com/wakatime/wakatime-cli/pull/1678) Skip oversized Antigravity SQLite rows

- **Problem:** one database row over 10 MiB stopped the Antigravity parser with `string or blob too big (18)`, so the remaining Antigravity sessions were not parsed. [#1687](https://github.com/wakatime/wakatime-cli/issues/1687) reports the same error.
- **Fix:** the queries skip rows over the limit, and the SQLite connection limit leaves 128 bytes for record overhead so that rows just under the limit can still be read.
- **Review:** the maintainer asked for two changes on 2026-11-25, and I pushed both the same day.

## wakatime/antigravity-wakatime

### [#8](https://github.com/wakatime/antigravity-wakatime/pull/8) Fix Windows hook command execution

- **Problem:** on Windows, every hook failed with `'scripts' is not recognized as an internal or external command`, because `cmd.exe` does not accept the `/` in `scripts/run`. Reported in [#6](https://github.com/wakatime/antigravity-wakatime/issues/6).
- **Fix:** the hooks call `node bin/antigravity-cli-wakatime.js` directly, which works in both `cmd.exe` and `sh`.
- **Review:** the maintainer asked for a single launcher instead of my first version, which tried `scripts\run.cmd` and fell back to `scripts/run` with `||`. I pushed that change on 2026-12-28. The new test runs the exact hook commands and passes on macOS and Windows 11.
