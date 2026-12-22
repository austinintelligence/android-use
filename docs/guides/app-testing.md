# Testing apps with `au test`

The command grammar an agent uses is also a readable test language. A test file is one command per line; nothing needs a model to run it.

```text
# login.au
reset app "dev.codex.aubench"
open app "AU Benchmark Fixture"
type "order 42" in "Fixture text" then tap "SUBMIT FORM"
expect screen "Submitted: order 42"
tap "Benchmark toggle"
expect screen "=on" within 8 seconds
expect no screen "Loading"
```

Run files with `au test tests/*.au --junit out.xml` against a device or emulator that `au setup` has made ready (`--target NAME` picks an emulator). Each file is one test case, named after the file; a failing line stops that file, reports its number and the screen as it was, and the other files still run. Each file prints `PASS` or `FAIL`, `--junit` also writes JUnit XML for CI, and the exit code is 1 when anything failed.

| Line | Meaning |
| --- | --- |
| any `android_act` command | Runs it; an error or a miss fails the line. `then` chains work. |
| `reset app "PKG"` / `clear app "PKG"` | `am force-stop` / `pm clear` through adb, for a known start. `PKG` is a package name, and `clear app` erases that app's data. |
| `expect screen "TEXT" [within N seconds]` | Waits up to N seconds (default 5, at most 60) for the text on screen (the full listing, so rows the short listing folds still count). The match is exact and case-sensitive, against rows as `screen full` prints them, so `"=on"` matches a switch that is on. |
| `expect no screen "TEXT" [within N seconds]` | The same, for text that must be gone. |
| `expect result "TEXT"` | The previous command's reply contains the text. |

A line that starts with `#` is a comment, and blank lines are skipped. The same session layer runs the lines, so `policy.toml` applies to tests too (a whole run counts against `actions.max_per_session`), and a run leaves a [trace](control.md#traces) like any session.

## From an agent session to a test

Let an agent explore once, find the session with `au trace list`, then write it out:

```sh
au trace to-test ID --json | jq -r .text > tests/login.au
```

`au trace` prints a JSON object whose `text` field is the test file, which is why the command goes through `jq` (any JSON tool works); redirecting `au trace to-test ID` alone saves the JSON wrapper, not a test. The file holds the commands that ran to the end, without the misses; add `expect screen` lines after the steps that matter. A `run routine` step comes back as a comment, because traces keep routine values redacted: write the values back in, or the routine's own commands. A trace that typed redacted text (`***`) is refused: edit that step by hand so the test does not depend on a secret.

## The lab screens

`cargo xtask android` also builds the fixture app's lab. Open it with `OPEN LAB` on the fixture's main screen, or go straight to one screen with `adb shell am start -n dev.codex.aubench/.LabActivity --es screen late`; the screens are `late`, `popup`, `ask`, `catalog`, `risky`, `injected`, `form`, `web` and `persist`. In order, they are a late-loading list, a popup menu and bottom sheet, a location-style dialog, a 200-row catalog, risky buttons that only count their taps, text that looks like instructions, a form with different keyboards, a web view, and a toggle that survives a force-stop. They give tests a deterministic app to aim at.
