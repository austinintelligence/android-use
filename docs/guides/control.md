# Control what an agent may do

Android Use keeps a person in charge. Everything here is optional, off until you use it, and enforced by the program on your computer or by the helper on the phone, never by the agent's own good behavior.

| You want to | Use |
| --- | --- |
| Limit which apps, captures, and how many steps | [`policy.toml`](#policytoml) |
| Approve one sensitive action yourself | [`ask phone`](#approve-on-the-phone) |
| Let the agent sign in without seeing the password | [Secrets](#secrets-the-agent-never-sees) |
| Watch, pause, or stop a running session | [`au watch`](#pause-and-stop) |
| Review what happened afterwards | [Traces](#traces) |
| Replay something that worked | [Routines](#routines) |

In this guide, a command shown as `read NAME` is sent to the `android_read` tool as `NAME` (from a shell: `au read NAME`); every other command goes to `android_act` (`au act '…'`).

## policy.toml

Put `policy.toml` in the state folder, `AU_HOME` ([where that is](../reference/environment.md#environment-variables)). The file is a small TOML subset: `key = "text"`, `true`, a number, or `["a", "b"]`, with `#` comments. A file that does not parse, or that has a key not listed here, stops every command with the line number; it never means "no policy".

```toml
apps.allow = ["com.android.settings", "Clock"]   # only these may be opened (name or package)
apps.deny = ["com.example.bank"]                 # these never may
risky.extra = ["unsubscribe", "cancel"]          # more words that make a guessed label a miss
actions.max_per_session = 200                    # steps; a command that would pass it is refused whole
capture.allow = false                            # no camera, microphone, screen capture or recording
codes.apps = ["com.example.bank"]                # apps `read code from notification` may read
files.dir = "/home/me/au-files"                  # the one folder push file and pull file may use
```

Values cannot contain backslashes, so on Windows write paths with forward slashes: `files.dir = "C:/Users/me/au-files"`. `files.dir` must be an absolute path.

The policy is read when a session starts. After editing it, restart `au serve` (reload the agent's MCP server); `au act`, `au read`, and `au test` read it on every run. `read policy` shows what is in force.

An app is matched on its package and its launcher name (and on the name the agent gave when that name is a package or "Settings"), so denying `Settings` also stops `open app "com.android.settings"` and `open setting "wifi"`. The rule covers the app on screen, not only `open app`: while an app the policy keeps out is in front, only `press back` and `press home` run, and a command that leads into one (a link, a notification, a home-screen tap) is answered with Home. Packages with no launcher entry (the home screen, system UI) are not restricted. A blocked command returns `blocked_by_policy`, names the rule, and runs nothing.

Three limits to know:

- `actions.max_per_session` counts within one process: one `au serve` session or one `au test` run. Separate `au act` calls from a shell each start at zero, so it does not cap an agent that works through the shell.
- `capture.allow = false` also keeps the automatic screen images out of replies, so an agent then works from text alone.
- `codes.apps` limits the convenience command only. Notification text is still readable through `notifications` once you grant notification access; keep that access off for phones where it matters.

Policy, secrets, routines, traces and the `au watch` control file live in `AU_HOME` itself and apply to every target, including emulator targets selected with `--target`.

## Android's own prompts

While one of Android's permission or install prompts is on screen, the agent can only `press back` or `press home`. Nothing here turns that off: a person answers those prompts on the device.

## Approve on the phone

`ask phone "Pay $25 to Alex?" then tap "Pay $25"` shows a full-screen **Allow once / Deny** prompt on the phone with the question and the exact steps that will run. The question is at most 300 characters, and so are the steps, so you always see all of them; a longer chain is refused and the agent must ask about fewer steps. `ask phone "QUESTION"` with no steps only returns your answer.

While it waits, the helper runs no actions at all, so no agent or process can press its buttons; it is not shown over the lock screen. `denied` comes back if you deny, if nobody answers in two minutes, or if the screen's labels changed while you decided, and a Stop or pause pressed meanwhile still applies. One approval can wait at a time. This needs a helper from 1.4 or later (`au update`).

## Secrets the agent never sees

```text
printf %s "$BANK_PIN" | au secret add "bank pin" --apps com.example.bank
```

Run `au secret add` without a pipe and it asks for the value with typing hidden. `--apps` takes one or more package names, separated by commas; a launcher name is not accepted. A name is 1 to 48 letters, digits, spaces, `-` or `_`; a value is 1 to 256 characters with no double quotes, backslashes, or control characters. Adding a name again replaces its value and app list. `au secret list` (or `read secrets`) shows names and apps, never values; `au secret remove NAME` deletes one.

The value goes to the system store (macOS Keychain, Secret Service through `secret-tool` on Linux, a per-user DPAPI file on Windows). On Linux, install `secret-tool` (libsecret) and unlock your keyring first. Only the name and the allowed apps are kept in `AU_HOME`. The value reaches the store's own tool on its standard input, never in a process's arguments.

The agent then sends `type secret "bank pin" in "PIN"` as the first step of a command, one secret per command. It is typed only into a single field the helper itself flags as a password field, in an allowed app, and only when no plain field on screen imitates one; the value is removed from every reply, error, trace and routine, and a line holding any piece of it is hidden whole.

## Pause and stop

`au watch` prints a link to a page on this computer (loopback only, with a token; `--port N` picks the port) that shows the latest session's commands and results as they happen. Keep the link private: the token in it is what lets a browser press the buttons.

- **Pause** makes the next change come back as `paused`. Reads still work.
- **Resume** lets changes run again, also after Stop.
- **Stop** refuses every command, reads included, with `stopped`, until you press Resume or a new `au serve` starts.

The buttons apply to every session on this computer, whichever target it drives. The helper's notification on the phone has its own **Stop**, which turns the helper off until `au setup` runs again.

## Traces

Every session writes a trace you can review: `au trace list`, `au trace show ID`, `au trace export ID` (one HTML page, no scripts), and `au trace to-test ID` ([testing apps](app-testing.md)). One `au serve` session is one trace; so is each `au read`, `au act`, or `au test` run. These commands print a JSON object whose `text` field is the content, so to save a page: `au trace export ID --json | jq -r .text > trace.html`.

A trace holds each command and the start of its reply (up to 4,000 characters), so it contains screen, page, and notification text the agent saw. Before anything is written, these are replaced by `***` or left out:

- text typed into password, PIN, code, token and similar fields, or into a field with no name to judge by (`e12`), whatever the spelling (`type`/`TYPE`, `in`/`into`, curly quotes);
- clipboard text and routine values;
- the whole reply to a command that typed hidden text, and a code read from a notification.

Traces are private to you (mode 0600 on macOS and Linux); one older than 7 days is deleted the next time a session starts. Delete a file under `AU_HOME/traces/` to remove one sooner.

## Waiting and files

- `wait for notification [from "APP"] up to N seconds` (N is 1 to 120) returns the next new notification. `APP` matches a package, one dotted part of a package (`bank` for `com.example.bank`), or the notification's title. It needs notification access.
- `read code from notification "APP"` returns the 4 to 8 digit code in the newest matching notification (`123 456` counts as one code), if `codes.apps` lists the app by package or by that title.
- `push file "NAME"` and `pull file "NAME"` copy between `files.dir` and the phone's Downloads, and are off until `files.dir` is set. Only plain file names (1 to 100 letters, digits, spaces, `.`, `_`, `-`, not starting with a dot) and regular files (not folders), nothing over 64 MB, links out of the folder are refused, a pull never replaces a file, and each transfer counts against `actions.max_per_session`. The reply gives the file's SHA-256. Agents should ask first.
- `read audit` lists unnamed and duplicate controls on the screen and counts disabled ones; `eN` already names every unlabeled control.

## Routines

After a command works, in the same session, `save routine "set timeout" from last with "30 seconds"` stores it with that value as a parameter; `run routine "set timeout" with "1 minute"` runs it again in one call. A routine is text: it is parsed, checked and journaled like any command, and a changed screen is a miss. `read routines` lists them.

- "The same session" means the same `au serve` process, so saving works over MCP. Separate `au act` calls do not share a last command; running a saved routine works from anywhere.
- A name is 1 to 48 letters, digits, spaces, `-` or `_`. A routine takes up to 8 values. Each value named in `save` must appear in double quotes in the saved command, and `run` must give exactly as many.
- Routines are files, `AU_HOME/routines/NAME.txt` (spaces become `-`), with `{1}`, `{2}` where the values go. Saving a name again replaces it; delete the file to remove one. Because routines are shared by every target, a routine saved on an emulator also runs on your phone.
