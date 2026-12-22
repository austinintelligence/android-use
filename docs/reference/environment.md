# Environment, files, and results

## Environment variables

| Variable | Used by | Effect |
| --- | --- | --- |
| `AU_HOME` | `au` | Directory for local state ([what it holds](#files)). Default: `%LOCALAPPDATA%\AndroidUse` on Windows, else `$XDG_STATE_HOME/android-use` or `~/.local/state/android-use`. |
| `AU_TARGET` | `au` | Target to act on, the same as `--target NAME`. Default: your enrolled device. |
| `AU_ADB` | `au` | Absolute path of a trusted `adb`. Otherwise `ANDROID_SDK_ROOT`/`ANDROID_HOME` platform-tools, then `PATH`. |
| `ANDROID_HOME`, `ANDROID_SDK_ROOT` | `au emulator` | Android SDK location (also searched in the usual Android Studio folders). |
| `ANDROID_ADB_SERVER_PORT` | `au` | Port of the local adb server `au` talks to. Default 5037. |
| `AU_IMAGE_MAX_EDGE` | `au` | Longest side of screen images in pixels (256–4096). Each screen uses the lower of this and its own limit: 1568 dense text, 1280 ordinary UI, 960 sparse. |
| `AU_IMAGE_BUDGET_KB` | `au` | Target image size in KB (32–4096). Default 350. |
| `AU_BIN` | npm launcher | Use this `au` instead of the packaged one (for testing a local build). Skips the integrity check and warns on stderr every run. |
| `ANDROID_USE_VERSION`, `AU_INSTALL_DIR` | install scripts | Install a specific release; install somewhere other than the default folder. |
| `AU_REQUIRE_ATTESTATION` | install scripts | `1` makes the script fail when it cannot verify the build attestation with the GitHub CLI, instead of skipping that check. |
| `XDG_CONFIG_HOME` | `au install` | Where agent configuration is looked for on Linux (OpenCode on every platform). Default `~/.config`. |
| `AU_DEV_APK` | running `au` | Any value lets a release `au` install a helper APK that is not signed by the release key, with `-t`; for tests and source builds. Debug builds always allow it. |
| `AU_EMBED_APK` | building `au` | Path of the helper APK to compile in; set by the release build. |

An `AU_IMAGE_*` value outside its range is ignored. Development variables (`BENCH_*`, `E2E_*`, `AU_GRADLE`, `AU_QUIET_MS`) are in [testing](../contributing/testing.md).

## Files

Everything lives under `AU_HOME`, private to your user on macOS and Linux (folders 0700, files 0600). A shared `AU_HOME` on CI must become per user.

| Path | Holds | Removed by |
| --- | --- | --- |
| `device.json` | The enrolled device of the default target. | `au uninstall` |
| `operations.jsonl` | The journal: operation ids, digests, and outcomes, never screen or media content. | `au uninstall` |
| `artifacts/` | Captures, recordings, and images saved by `au act`. Deleted after 7 days, when a target next opens. | `au uninstall` |
| `policy.toml` | Your rules ([control](../guides/control.md)). You write it; `au` only reads it. | You |
| `secrets.json` | Secret names and the apps each may be typed into. Values are in the system store (on Windows, DPAPI files under `secrets/`). | `au secret remove NAME` |
| `routines/NAME.txt` | One saved routine per file, as command text. | You (delete the file) |
| `traces/ID.jsonl` | One trace per `au serve` session, and one per `au read`, `au act`, or `au test` run: each command and up to 4,000 characters of its reply, which includes screen text. Deleted after 7 days, when a session next starts. | You, or the 7-day limit |
| `control.json` | Pause and Stop from `au watch`. Cleared when `au serve` starts. | `au serve` |
| `targets/NAME/` | An emulator target's own `device.json`, journal, and `artifacts/`, plus `target.json`, `instance` (its identity), and `emulator.log`. | `au emulator destroy NAME --yes` |
| `emulators/avd/` | Emulator disks. | `au emulator destroy NAME --yes` |

Policy, secrets, routines, traces, and the control file are shared by every target. `au uninstall` removes only the first three rows, for the target it is run on, and the helper app from that device; agent registrations stay until `au uninstall AGENT`. To remove everything, also delete the `AU_HOME` folder and run `au secret remove` for each secret.

## Output

On a terminal, `au` prints plain text; otherwise (or with `--json`) one JSON object per command: `{"ok":1,…}` on success, `{"ok":0,"e":CODE,"m":MESSAGE}` on failure. Force either form with `--human` or `--json`. `au read` and `au act` put the reply in `text`, and the path of a saved image in `image`.

Exit status is 0 on success and 1 on failure (`au test` exits 1 when any test file failed). One exception matters in scripts: `au doctor` and `au emulator doctor` exit 0 whenever they could run their checks, and report the result in `ok` (and `ready` for `au doctor`).

`au trace` and `au secret list` have no plain-text form: they print the JSON object in a terminal too. Take the content from `text`, for example `au trace export ID --json | jq -r .text > trace.html`.

## Error codes

The `e` field of a failed command, and the word an agent sees in a failed tool result.

| `e` | Meaning |
| --- | --- |
| `args` | The command or its arguments were not understood. Also a `policy.toml` that does not parse, which stops every command until it is fixed. |
| `device` | No usable device or ADB: connect, unlock, or fix the SDK. Also a second `au serve` for a target that already has one. |
| `identity` | The device is not the one enrolled for this target. |
| `helper`, `auth`, `sequence`, `protocol` | The on-device helper did not answer correctly; `au doctor` and `au repair` fix it. |
| `locked`, `screen_off` | The phone is locked, or its screen is off. Nothing ran; unlock or wake it and resend. |
| `helper_killed` | The helper is not running. Nothing ran; run `au setup`. |
| `stopped` | A person pressed Stop, on the helper's notification (run `au setup` to turn it back on) or in `au watch` (press Resume there, or start a new `au serve`). |
| `paused` | A person pressed Pause in `au watch`. Nothing ran; reads still work. |
| `blocked_by_policy` | `policy.toml`, or Android's own permission prompt, forbids the command. Nothing ran. |
| `denied` | An `ask phone` approval was denied, timed out, or the screen changed while it waited. Nothing ran. |
| `stale` | The screen changed before the action; nothing ran. Retry. |
| `ambiguous`, `missing` | A label matched several items, or none. |
| `partial`, `unknown` | Some steps ran, or the host cannot prove whether they did. Read before changing anything. |
| `timeout`, `bounds` | A deadline or size limit was hit. |
| `permission` | Android denied a capability; the user grants it on the device. |
| `unsupported`, `artifact`, `io` | The device or helper lacks a feature (an old helper: `au update`); an artifact was missing; a local file error. |

What an agent should do after each: [agent protocol](agent-protocol.md#results). What a person should do: [troubleshooting](../guides/troubleshooting.md).
