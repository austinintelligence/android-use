# Production guidance

Android Use is designed for one locally enrolled device per server process. For unattended or shared environments:

- Give the Android device and host OS account a single clear owner.
- Keep ADB and the MCP process private. Do not expose stdio through an unauthenticated network bridge.
- Treat USB debugging trust as device-control authority.
- Grant camera, microphone, location, notification, and screen-capture permissions only when required.
- Store artifacts on encrypted host storage and define a retention policy.
- Supervise the `au serve` process and start a fresh process when changing devices.
- Write a `policy.toml` ([control](control.md)): allow only the apps the job needs, set `capture.allow = false` unless the job captures, and cap steps with `actions.max_per_session`. Run the agent through `au serve`: the step cap counts within one process, so it does not span separate `au act` calls.
- Keep credentials out of prompts and logs: store them with `au secret add` and have the agent send `type secret`.
- Require human confirmation for purchases, submissions, account changes, deletion, and privacy-sensitive capture. `ask phone` puts that confirmation on the device, where the agent cannot answer it.
- Traces hold the screen text an agent read, for 7 days. Protect `AU_HOME/traces` like the artifacts, and delete traces sooner if your retention rules need it.
- In scripts and CI, read `ready` from `au doctor --json`; its exit status is 0 even when the device is not ready. `au test` exits 1 on a failed test and needs no model.
- Reconcile `partial` and `unknown` outcomes from observed device state. Do not build automatic mutation retries around them.

There is no built-in fleet scheduler, tenancy layer, or remote broker. Add your own authenticated transport and authorization boundary if you place Android Use behind a service.
