# SerialWarden

A serial port broker for firmware development. One daemon owns the port; humans, AI agents, and flashing tools all attach as clients.

The premise: a serial port is a single-owner resource, but firmware development has become a multi-party activity. An engineer wants a terminal open. A flashing tool needs the same device node. An AI agent wants to watch the log. Today these three fight over one file descriptor, and the loser is usually the boot log — the part that mattered.

SerialWarden separates **ownership of the port** from **use of the data**. A daemon holds the device open and records continuously; everyone else queries a shared, timestamped, append-only stream.

## Documents

| Page | What it covers |
|---|---|
| [Product requirements](Product-requirements) | Problem, users, requirements, non-goals, success metrics |
| [Architecture](Architecture) | Components, process model, key decisions and their rationale |
| [Event stream and storage](Event-stream-and-storage) | Record schema, segment files, cursors, crash recovery |
| [Client protocol](Client-protocol) | UDS handshake, request set, MCP tool surface |
| [Security model](Security-model) | Write gate, log-as-untrusted-data, audit trail, threat model |
| [UX design](UX-design) | Screen specs and the interaction principles behind them |
| [Task breakdown](https://github.com/SheldonChangL/serialwarden/blob/main/TASKS.md) | 24 tasks across 7 milestones, with acceptance criteria |

## Status

M0-M6 complete: workspace/CI, mock-device test fixture, device detection and
hotplug, the recording engine, port I/O and configuration, the UDS client
protocol, the full CLI (`tail`/`write`/`config`/`clients`/`run`/`export`/
`audit`/`approvals`/`service install`), the MCP bridge (read tools plus gated
write), the write gate and approval flow, the embedded web GUI (live log,
timeline, approval cards, clients/audit/export panels), and packaging
(Homebrew, a Linux install script/deb, launchd/systemd service units). See
the [README](https://github.com/SheldonChangL/serialwarden#readme) for
installation and [TASKS.md](https://github.com/SheldonChangL/serialwarden/blob/main/TASKS.md)
for the full task-by-task history.

Target platforms are macOS and Linux, shipped as a single Rust binary.

## The one-paragraph version

Recording starts when the device enumerates, not when you open a terminal, so the boot log is never lost to a race. Flashing tools take a temporary lease and the gap is written into the stream as an explicit event rather than a silent hole. Agents get `wait_for(pattern, timeout)` and cursor-based reads instead of a blocking `cat` that would exhaust a context window. Writes from agents pass through a gate: whitelisted commands run, unknown ones wait for a human, and destructive patterns always require approval. Every byte written to the device is attributable to a named client.
