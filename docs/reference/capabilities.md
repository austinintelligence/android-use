# Capabilities

`au read capabilities` reports what the connected device and its current permissions actually support. Trust that output over this page for a particular device.

## See the screen

`screen` lists what is visible, one row per line, with controls marked and their state shown (`sw Wi-Fi=on`, `edit Email="x"`). `screen full` adds descriptive subtitles. Controls with no label get a number (`e7`), and a screen with little text comes with an image that carries the same numbers on boxes. A run of six or more look-alike plain rows is folded to its first two and last with a `… +N more like` line between; `screen full` lists them all. One line above the rows notes an open dialog or popup, the keyboard, or one of Android's own permission prompts. After an action, the result is the new screen or only what changed. [Reading a screen](agent-protocol.md#reading-a-screen) has the format.

## Act on Android

Tap and long press by label or number; type into a field; scroll the main list or a labeled area, or `scroll … until "TEXT"`; system keys, swipes, and point taps on an attached image; open an app by its display name; bounded waits; assertions (`verify text "…" exists`). Up to 16 steps join with `then`, and a read can end the chain.

Each plan names the UI it was built from; if the screen changed first, nothing runs (`stale`). A label that is only a close match is used when it is safe and reported; risky words (delete, pay, send) never match loosely.

## Control what an agent may do

`policy.toml`, secrets, approvals on the phone, pause and stop, traces, routines, notification waits and file transfer are described in [control](../guides/control.md). They only restrict or repeat what the commands above can already do. The same commands run without a model as tests: [testing apps](../guides/app-testing.md).

## Use Chrome

List and select tabs; read a page's title, text, and interactive elements; open a link; click, focus, type, send keys, scroll; wait for text; reload; go back or forward; capture a page screenshot. Chrome must expose its Android debugging socket (open it once). Agents cannot run arbitrary page JavaScript.

## Device state

- Notifications: list by title and text, newest first, and open, dismiss, or invoke one by its title (`run notification action "ACTION" on "TITLE"` when it has several actions), after you enable notification access.
- Location: a one-shot read, when the helper has permission.
- Camera: rear or front still, after Android permission.
- Microphone: bounded mono WAV of up to 30 seconds, after Android permission.
- Screen recording: a bounded MP4 of up to 30 seconds, after you grant Android's screen-capture prompt for that process. On Android 14 and later each grant covers one recording; `screen_record` reads false again until you allow screen recording in the Android-Use app.
- Images: crop PNG captures and compare two screens through bounded hashes and sampled differences.
- Captures stay on the phone for 24 hours at most; copies fetched to the computer are kept in its private artifact folder for 7 days.
- `capture.allow = false` in `policy.toml` turns all of the capture commands off.

## Window tree (not an agent command)

This is helper-protocol detail for people building on Android Use; no `android_read` command returns it. The helper reports status capability bit 3 (value 8) when it can dump every window with the `tree` op: each window's type, layer, display, bounds, title, and package, and its node tree (class, text, description, view id, bounds, flags). Password text is never sent, and a reply is capped at 2,048 nodes and 900 KB, with a `truncated` flag and counts when cut short. `screen` uses each window's header, when the helper has this bit, to note an open dialog, the keyboard, and Android's own permission prompts, and `type secret` uses the node flags to confirm a password field; neither sends the node tree to the agent.

## Targets

One session drives one device. Besides your phone, `au emulator` creates local emulators that each act as a separate target, with snapshots for quick resets ([emulators](../guides/emulators.md)).

## Not included

No language model, cloud device farm, remote broker, root access, silent permission bypass, arbitrary shell tool, or page-JavaScript runtime. Behavior and accessible labels vary by Android version and maker.
