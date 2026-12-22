# Android Use documentation

## Get started

- [Install](guides/install.md): npm, Homebrew, the install script, or an archive; first-run approvals; every supported platform.
- [Agent quickstart](agents/quickstart.md): connect Claude Code, Codex, Cursor, or any MCP client.
- [Client setup](agents/clients.md): per-client configuration and shell use without MCP.
- [Agent installation and recovery](agents/install.md): the prompt an agent can follow to install and fix Android Use.
- [Emulators and targets](guides/emulators.md): no phone needed; run several devices side by side.
- [Examples](../examples/README.md)

## Use it

- [Workflows](guides/workflows.md): look once, act and verify, recover.
- [Control](guides/control.md): `policy.toml`, approvals on the phone, secrets, pause and stop, traces, routines.
- [Testing apps with `au test`](guides/app-testing.md): the command grammar as a test language, with JUnit output.
- [Troubleshooting](guides/troubleshooting.md): by symptom and by the result code the agent reports.
- [Production guidance](guides/production.md): unattended and shared setups.

## Reference

- [CLI](reference/cli.md): every `au` command and flag.
- [Agent protocol](reference/agent-protocol.md): the two tools, how to read a screen, and what each result means.
- [Command list](../skills/android-use/references/protocol.md): every command form, generated from the parser's table (`au read help` prints the same, plus routines, secrets, and approvals).
- [Environment, files, and results](reference/environment.md): variables, what is stored where, output shape, and error codes.
- [Capabilities](reference/capabilities.md): what an agent can and cannot do.

## Concepts

- [Architecture](concepts/architecture.md): the two halves, one action end to end, and the module map.
- [Security model](concepts/security-model.md): who is trusted with what, and what is not protected.
- [Token budget](concepts/token-budget.md): what Android Use costs an agent and how that is held down.
- [SECURITY.md](../SECURITY.md): supported versions and how to report a vulnerability.

## Contribute

- [Development](contributing/development.md) · [Testing](contributing/testing.md) · [Releasing](contributing/release.md)
- [1.4 design and test plan](design/1.4.md) · [Measurements](design/measurements.md) · [Remote broker proposal](design/remote-broker.md)
