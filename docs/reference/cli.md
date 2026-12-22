# CLI reference

Run `au setup` once with one authorized, unlocked Android device. Use `au doctor` when anything needs attention. Output is plain text in a terminal and one JSON object otherwise; force either with `--human` or `--json`.

| Command | Purpose |
| --- | --- |
| `au setup [APK] [--no-agents]` | Enroll the device, install or update the helper, open the Accessibility screen, then register every agent found (`--no-agents` skips that). |
| `au doctor` | Explain missing device, helper, or permission state, with a resumable `next_step`. Exits 0 even when not ready: read `ready`. |
| `au status` | Quick readiness check; also notes battery optimization and TalkBack. |
| `au read COMMAND` | Same as the `android_read` tool, e.g. `au read screen`, `au read 'find "Wi-Fi"'`. |
| `au act COMMAND` | Same as the `android_act` tool, e.g. `au act 'tap "Wi-Fi"'`. Images are saved and returned as a path. |
| `au serve --mcp` | MCP server over stdio for agent clients. |
| `au install [AGENT\|all] [--dry-run] [--force]` | Register the MCP server with agent clients; see [client setup](../agents/clients.md). |
| `au test FILE... [--junit PATH]` | Run end-to-end test files written in the command grammar; exit 1 on a failure. See [testing apps](../guides/app-testing.md). |
| `au trace list\|show ID\|export ID\|to-test ID` | Review a session, export it as one HTML page, or turn it into a test. |
| `au secret add NAME --apps PKG[,PKG]\|list\|remove NAME` | Keep a value in the system store for `type secret`; `add` reads it from stdin. See [control](../guides/control.md). |
| `au watch [--port N]` | A loopback page with the live command log and Pause, Resume and Stop. |
| `au devices` | List connected device endpoints and their states. |
| `au enroll ENDPOINT` | Bind one connected hardware identity when several devices are attached. |
| `au repair [APK]` / `au update [APK]` | Reinstall or update the helper. |
| `au uninstall [--dry-run]` | Remove the helper and the device's enrollment, journal, and artifacts ([what stays](environment.md#files)). `--dry-run` only lists what would go. Refuses while `au serve` runs; unknown flags are errors. `au uninstall AGENT [--dry-run] [--force]` removes one agent's entry; `--force` also one au did not write. |
| `au emulator doctor\|install\|images\|create\|start\|stop\|status\|list\|snapshot\|destroy` | Create and run emulators as separate targets. See [emulators](../guides/emulators.md). |
| `au targets` | List the default target and each emulator target. |
| `--target NAME` | With any command, act on that target instead of the default. `AU_TARGET` is the same. |
| `au version`, `au help` | Version and command list. |

`au trace` and `au secret list` print one JSON object even in a terminal; the content is its `text` field, e.g. `au trace to-test ID --json | jq -r .text > login.au`.

Environment variables, state files, output shape, and error codes: [environment](environment.md). Grammar and results: [agent protocol](agent-protocol.md).
