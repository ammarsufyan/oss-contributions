# oss-contributions

My pull requests to open source projects. Status as of 2026-12-30.

## Open

| Project | Pull request | Opened | Status |
| --- | --- | --- | --- |
| [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) | [#5587](https://github.com/vorssaint/vorssaint-utils/pull/5587) Reopen menu bar apps after a restart in Kill Process | 2026-12-30 | Waiting for review |
| [react/react](https://github.com/react/react) | [#39015](https://github.com/react/react/pull/39015) Fix missing styles when an uncommitted render used the same href | 2026-12-30 | Waiting for review |
| [made-in-common/unifont](https://github.com/made-in-common/unifont) | [#610](https://github.com/made-in-common/unifont/pull/610) Resolve Fontsource subsets missing from the API response | 2026-12-30 | Waiting for review |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | [#68301](https://github.com/pingdotgg/t3code/pull/68301) Hide the macOS permission helper while a Settings dialog is open | 2026-12-29 | Tested with the real macOS dialog, waiting for review |
| [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) | [#5544](https://github.com/vorssaint/vorssaint-utils/pull/5544) Treat menu bar apps as running in the Command Bar | 2026-12-29 | Waiting for review |
| [wakatime/claude-code-wakatime](https://github.com/wakatime/claude-code-wakatime) | [#33](https://github.com/wakatime/claude-code-wakatime/pull/33) Check the wakatime-cli version only when a heartbeat is due | 2026-12-28 | Waiting for review |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | [#67863](https://github.com/pingdotgg/t3code/pull/67863) Keep full resolution in macOS SnapShots on Retina displays | 2026-12-28 | A maintainer is continuing it |
| [react/react](https://github.com/react/react) | [#38983](https://github.com/react/react/pull/38983) Cache component stack frames in production | 2026-12-28 | Waiting for review |
| [react/react](https://github.com/react/react) | [#38980](https://github.com/react/react/pull/38980) Resolve function declaration names in the parent scope | 2026-12-28 | Waiting for review |
| [wakatime/wakatime-cli](https://github.com/wakatime/wakatime-cli) | [#1678](https://github.com/wakatime/wakatime-cli/pull/1678) Skip oversized Antigravity SQLite rows | 2026-11-25 | Review changes made, waiting for re-review |
| [wakatime/antigravity-wakatime](https://github.com/wakatime/antigravity-wakatime) | [#8](https://github.com/wakatime/antigravity-wakatime/pull/8) Fix Windows hook command execution | 2026-11-25 | Review changes made, waiting for re-review |

## Merged

| Project | Pull request | Opened | Merged |
| --- | --- | --- | --- |
| [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) | [#7574](https://github.com/gelenmedya/rustyfiles/pull/7574) Keep typing smooth in the macOS Settings search | 2026-12-29 | 2026-12-29 |
| [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) | [#7335](https://github.com/gelenmedya/rustyfiles/pull/7335) Show a file's tag colours beside its name on macOS | 2026-12-28 | 2026-12-29 |
| [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) | [#7333](https://github.com/gelenmedya/rustyfiles/pull/7333) Count cloned files once in a folder's size on disk on macOS | 2026-12-28 | 2026-12-29 |
| [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) | [#7330](https://github.com/gelenmedya/rustyfiles/pull/7330) Show system icons for Developer, Sites and Utilities on macOS | 2026-12-28 | 2026-12-29 |
| [callstack/agent-device](https://github.com/callstack/agent-device) | [#6090](https://github.com/callstack/agent-device/pull/6090) Keep a shut-down simulator off on close | 2026-12-28 | 2026-12-28 |

## Closed

| Project | Pull request | Opened | Closed | Reason |
| --- | --- | --- | --- | --- |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | [#69016](https://github.com/pingdotgg/t3code/pull/69016) Keep OpenCode commands when a model reuses a call ID | 2026-12-30 | 2026-12-30 | The maintainer fixed it in [#69023](https://github.com/pingdotgg/t3code/pull/69023) |

## made-in-common/unifont

### [#610](https://github.com/made-in-common/unifont/pull/610) Resolve Fontsource subsets missing from the API response

- **Problem:** some Fontsource fonts, such as STIX Two Math, failed to load with `Cannot read properties of undefined (reading 'url')`. Reported in [withastro/astro#19203](https://github.com/withastro/astro/issues/19203), because Astro uses this library.
- **Cause:** the Fontsource API can list a subset without giving any files for it, and the code assumed the files were always there.
- **Fix:** when a file is missing, the code uses the woff2 file from the font's npm package version.
- **Result:** STIX Two Math, Elastre, Material Icons and Bravura now resolve to files that exist. Two new tests fail without the fix. I have not tried it inside an Astro project.

## gelenmedya/rustyfiles

### [#7574](https://github.com/gelenmedya/rustyfiles/pull/7574) Keep typing smooth in the macOS Settings search

- **Problem:** typing in the Mac app's Settings search lagged. Reported in [#7539](https://github.com/gelenmedya/rustyfiles/issues/7539).
- **Cause:** each letter collected the rows of every page again, which took about 70 ms. Most of that went to asking macOS seven times whether the app opens at login.
- **Fix:** the rows are kept while a search is typed and dropped when a setting changes. The results wait for a 0.15 second pause in the typing.
- **Result:** from the second letter on, rebuilding the results went from 70–86 ms to under 6 ms. The app's self-test passes, and its new check fails without the fix. I have not typed in the running app by hand.

### [#7335](https://github.com/gelenmedya/rustyfiles/pull/7335) Show a file's tag colours beside its name on macOS

- **Problem:** the Mac file list never showed a tag's colour. Reported in [#7148](https://github.com/gelenmedya/rustyfiles/issues/7148).
- **Cause:** tags were read only for the Tags column, which is off by default and writes them as text. The list also did not refresh when a tag was given.
- **Fix:** each tag is a coloured dot after the name while the Tags column is off, as on Windows, and the list refreshes after a tag changes.
- **Result:** the app's self-test passes with three new checks. The Tags column itself is left to [#5538](https://github.com/gelenmedya/rustyfiles/pull/5538) by vicode360, which already adds colours there.

### [#7333](https://github.com/gelenmedya/rustyfiles/pull/7333) Count cloned files once in a folder's size on disk on macOS

- **Problem:** a folder full of APFS clones showed many times the space it takes. Reported in [#7187](https://github.com/gelenmedya/rustyfiles/issues/7187).
- **Cause:** APFS reports the full size for every clone, and the app added them all. Hard links were added once per name too.
- **Fix:** in the size on disk, blocks shared by clones or hard links count only the first time.
- **Result:** four clones of one app went from 191.9 MB to 48.0 MB. The normal "Calculate size", which adds up file lengths, still shows the large number. I asked the maintainer whether to change it, and the issue is still open. The fix is in the 1.3.6-beta.1 pre-release.

### [#7330](https://github.com/gelenmedya/rustyfiles/pull/7330) Show system icons for Developer, Sites and Utilities on macOS

- **Problem:** `~/Developer` had a plain folder icon in the file list and the sidebar, although macOS gives it a hammer icon. Reported in [#7164](https://github.com/gelenmedya/rustyfiles/issues/7164).
- **Cause:** the app keeps a list of the folders that macOS gives an icon of their own. `~/Developer`, `~/Sites`, `/Applications/Utilities` and `/System/Library` were missing from it.
- **Fix:** I added the four folders to the list, and a hammer for a pinned `~/Developer` in the sidebar.
- **Result:** all four show their system icon on macOS 27.3.1. The app's self-test passes, and its new check fails without the fix.

## vorssaint/vorssaint-utils

### [#5587](https://github.com/vorssaint/vorssaint-utils/pull/5587) Reopen menu bar apps after a restart in Kill Process

- **Problem:** Restart in Kill Process closed a menu bar app and never opened it again. I found it while testing [#5544](https://github.com/vorssaint/vorssaint-utils/pull/5544).
- **Cause:** it waited for a "this app has quit" notification that macOS does not send for menu bar apps.
- **Fix:** it now watches the app itself, which works for every kind of app.
- **Result:** in the running app, WakaTime closed and opened again, both from the Kill Process page and from its process row in the Command Bar. A new test fails without the fix.

### [#5544](https://github.com/vorssaint/vorssaint-utils/pull/5544) Treat menu bar apps as running in the Command Bar

- **Problem:** the Command Bar showed an open menu bar app as not running and did not offer Quit, Restart or Force Quit for it. Reported in [#5541](https://github.com/vorssaint/vorssaint-utils/issues/5541).
- **Cause:** it only looked for apps that have a Dock icon.
- **Fix:** the lookup includes menu bar apps too. They get no separate "Quit" row, because background helpers would fill the list. Restart now watches the app itself, because macOS does not send the usual "app has quit" notification for menu bar apps, so they closed and never came back.
- **Result:** in the running app, WakaTime now shows as running, and Quit, Restart and Force Quit all work on it. Version 3.4.7 showed neither the running dot nor the actions. The Command Bar tests pass, and the new ones fail without the fixes.

## pingdotgg/t3code

### [#69016](https://github.com/pingdotgg/t3code/pull/69016) Keep OpenCode commands when a model reuses a call ID

- **Problem:** with OpenCode, a command disappeared from its thread when another thread, or a later turn, ran a command with the same call ID. Reported in [#68991](https://github.com/pingdotgg/t3code/issues/68991).
- **Cause:** a command was saved under the ID that the model gave it. Some models, such as Kimi K2, start counting again in every conversation, so each one's first command is `functions.bash:0`.
- **Fix:** the saved ID now starts with the turn it belongs to. Subagents already had a prefix for their session, which now names the turn too.
- **Result:** with two threads that use the same ID, the first one keeps both of its commands. Before, it had none left. The new test fails without the fix. I tested with a replayed OpenCode server, not with a real Kimi model.
- **Review:** the maintainer juliusmarminge fixed the same bug in [#69023](https://github.com/pingdotgg/t3code/pull/69023), tested it with a real Kimi model, and closed this PR on 2026-12-30.

### [#68301](https://github.com/pingdotgg/t3code/pull/68301) Hide the macOS permission helper while a Settings dialog is open

- **Problem:** the floating "Drag T3 Code into the list above" helper covered the buttons of System Settings dialogs. Reported in [#68177](https://github.com/pingdotgg/t3code/issues/68177).
- **Cause:** the script that tracks System Settings took the first large window it found, which could be the dialog itself, and could not tell that a dialog was open.
- **Fix:** the script follows the main window and reports when a dialog is in front of it. The helper hides until the dialog closes.
- **Result:** with a test app in place of System Settings, the helper hides when a dialog opens and comes back when it closes. Before, it covered the dialog's buttons. The real dialog on macOS 27.3.1 gave the same result. I have not tried it with a packaged T3 Code build.
- **Review:** the maintainer juliusmarminge took the PR over on 2026-12-29, then stopped the same day. The fix is written and reviewed, but their test Mac runs macOS 26.6.2, which does not have the settings pane needed to prove it. The PR stays open for a person to finish or close. I ran the missing test on my Mac and [posted the result](https://github.com/pingdotgg/t3code/pull/68301#issuecomment-8185052653) the same day.

### [#67863](https://github.com/pingdotgg/t3code/pull/67863) Keep full resolution in macOS SnapShots on Retina displays

- **Problem:** on a Retina Mac, a SnapShot was saved at half the width and height that macOS captured, so small text was hard to read. Reported in [#67724](https://github.com/pingdotgg/t3code/issues/67724).
- **Cause:** the capture code always divided the image by the display's scale factor.
- **Fix:** I removed that step. The existing 2560x1600 limit still applies.
- **Result:** with my version, a 1147 pt wide test window was saved 2294 px wide instead of 1147 px. I tested with an image of the window itself, not with the real `screencapture` call.
- **Review:** the maintainer juliusmarminge took the PR over on 2026-12-28 and added a size budget, because full-size captures could be too big for the storage that drafts use. Large captures now keep only part of the extra detail, and never less than the old size.

## react/react

### [#39015](https://github.com/react/react/pull/39015) Fix missing styles when an uncommitted render used the same href

- **Problem:** if a render with a `<style>` was abandoned before it reached the page, a later `<link>` stylesheet with the same `href` was never loaded. The other way around, the new content never showed up. Reported in [#39007](https://github.com/react/react/issues/39007).
- **Cause:** both kinds share one list, keyed by `href`. The abandoned render left its entry there, and the other kind used it.
- **Fix:** an entry that never reached the page is no longer used for the other kind. If one render has both, only the first one inserted is kept.
- **Result:** both orders now insert the right element. Two new tests for this fail without the fix, and a third checks that only one of the two is inserted. I tested in jsdom, not in a real browser.

### [#38983](https://github.com/react/react/pull/38983) Cache component stack frames in production

- **Problem:** reading `componentStack` for many errors was much slower in production than in development. Reported in [#38981](https://github.com/react/react/issues/38981).
- **Cause:** React calls a component to find its stack frame. Development kept the result for each component, but production worked it out again for every stack.
- **Fix:** production now uses the same cache.
- **Result:** 20 aborted prerenders with 800 errors went from 683 ms to 14 ms, with the same stack text. A new test fails without the fix.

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
- **Review:** the maintainer agreed with the fix and asked that close never boot a simulator, even when its state cannot be read. I pushed that change and merged `main` on 2026-12-28. The maintainer then confirmed that nothing else needed to change and merged it the same day.

## wakatime/claude-code-wakatime

### [#33](https://github.com/wakatime/claude-code-wakatime/pull/33) Check the wakatime-cli version only when a heartbeat is due

- **Problem:** every Claude Code hook started `wakatime-cli` to check its version, even when the 60 second throttle then skipped the heartbeat. Reported in [#32](https://github.com/wakatime/claude-code-wakatime/issues/32).
- **Cause:** the version check ran before the throttle was read.
- **Fix:** the check now runs only when a heartbeat is about to be sent.
- **Result:** six hooks in a row start the version check once instead of six times. I tested with a stand-in for `wakatime-cli`.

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
