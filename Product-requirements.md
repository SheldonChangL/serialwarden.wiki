# Product requirements

## Problem

A serial port is a single-owner resource. On Linux a lock file convention discourages sharing; on macOS a second opener silently steals bytes; on Windows the second `open` simply fails. Firmware development, meanwhile, now routinely involves three parties wanting the same device node at once: the engineer's terminal, a flashing tool, and — increasingly — an AI agent asked to watch the log.

The consequences compound:

**The boot log is lost by construction.** Because a terminal must be closed before flashing, the several hundred milliseconds after reset — bootloader output, a panic tail from the previous run, a hardfault dump — fall into the gap between "device enumerates" and "human reopens terminal". This is precisely the window that matters most often.

**Silent data loss is indistinguishable from silent code paths.** A UART FIFO overrun or a USB-CDC buffer overflow drops log lines with no error surfaced to the operator. The engineer reads this as "execution stopped here" when the truth is "output stopped here". Framing errors are discarded by the host driver the same way.

**Timing is unmeasurable.** Raw UART carries no timestamps, and host-applied timestamps are distorted by USB buffering — an FTDI latency timer defaults to 16ms, coalescing small packets. The difference between "1ms apart" and "300ms apart" is decisive for timing bugs and currently invisible.

**Nothing is retained.** Terminal scrollback is bounded and dies with the session. Reconstructing "what happened 30 seconds before the crash" means reproducing the crash.

Adding an AI agent to this environment does not merely extend the contention problem — it introduces a different class of failure:

- Serial output is an unbounded stream; an agent's context window is not. A naive `cat /dev/ttyUSB0` blocks forever and, if it returns, floods the context.
- Request/response tool semantics do not map onto an event stream. There is no EOF, so "read until done" has no meaning. Without a `wait_for` primitive an agent falls back to `sleep`, which is unreliable.
- Agents lack the human's priors. Shown garbled output, an engineer's first thought is "wrong baud rate". An agent will confidently diagnose memory corruption and begin fixing a bug that does not exist.
- Log content is untrusted input. It may contain data from external devices, user-controlled fields, or — most commonly — natural-language strings the firmware author wrote, which an agent may mistake for instructions.
- Destructive writes are physically irreversible. A deleted file is recoverable from git; an erased bootloader or a written fuse means desoldering or JTAG recovery.

## Who this is for

**Primary:** firmware engineers working on MCU targets (ESP32, STM32, nRF, RP2040 and similar) who iterate through a flash-observe-modify loop many times a day, and who have started delegating log analysis to AI coding agents.

**Secondary:** teams running boards on shared lab machines, where the device is attached to a host the engineer reaches over SSH.

**Explicitly not targeted in v1:** production test-fixture automation, protocol reverse-engineering as a primary workflow, and multi-user access control across a team. The design does not preclude these; they are simply not what v1 is validated against.

## Goals

1. **Never lose a boot log.** Recording begins at device enumeration, independent of whether any client is attached.
2. **Make the port shareable.** A GUI, a CLI tail, an agent, and a flashing tool coexist without contention, and without any of them silently degrading the others.
3. **Give agents primitives that fit their execution model.** Bounded reads, cursors, and pattern-waiting rather than blocking streams.
4. **Make writes attributable and gateable.** Every byte sent to the device is recorded with its originator; destructive commands require explicit human approval.
5. **Present one shared truth.** Human and agent reference the same stream with the same sequence numbers, so "I didn't see that line" is resolvable rather than an argument.
6. **Be honest about what is not known.** Gaps, disconnections, dropped data, and unavailable error counters are recorded as events rather than smoothed over.

## Non-goals for v1

- **Protocol decoding.** No Modbus/CAN/SLIP parsers. Export raw bytes and let existing tools do it.
- **Remote multi-user access.** The daemon binds to localhost; remote use is SSH port-forwarding. No authentication layer, no TLS.
- **Being a terminal emulator.** No VT100 emulation, no full-screen TUI application support. SerialWarden is a broker and a log surface, not a replacement for `screen` when you genuinely need an interactive terminal — though for the common case of a line-oriented firmware CLI, it is.
- **Windows support.** Deferred; the COM port and overlapped I/O model differs enough to warrant separate design.
- **PTY passthrough.** See [Architecture](Architecture#lease-versus-pty-passthrough) for why lease mode was chosen instead for v1.

## Requirements

Priorities: **P0** ships in v1; **P1** ships in v1 if it does not delay the milestone; **P2** is explicitly deferred.

### Capture

| ID | Requirement | Priority |
|---|---|---|
| C1 | Recording starts within 300ms of device node appearance, with no client attached | P0 |
| C2 | Devices are identified by USB VID:PID plus serial number, stable across replug and renumbering | P0 |
| C3 | Every received byte is persisted with a monotonic sequence number and both monotonic and wall-clock timestamps | P0 |
| C4 | Data loss on process kill is bounded to the fsync window (1 second) | P0 |
| C5 | Disconnection and reconnection are recorded as in-band events; a reconnect never presents as a continuous stream | P0 |
| C6 | Framing, overrun, and parity error counters are surfaced where the platform provides them, and marked unavailable where it does not | P1 |

### Sharing

| ID | Requirement | Priority |
|---|---|---|
| S1 | Multiple clients read the same stream concurrently and receive byte-identical data | P0 |
| S2 | A flashing tool can take exclusive control of the device for the duration of a subprocess, after which the daemon reclaims it | P0 |
| S3 | The lease gap is recorded as an explicit event with start, end, command, and exit code | P0 |
| S4 | Clients are identified by self-reported name plus OS-verified pid and connection type (human, agent, tool) | P0 |
| S5 | An operator can list connected clients and revoke or downgrade any of them | P1 |

### Agent interface

| ID | Requirement | Priority |
|---|---|---|
| A1 | `wait_for(pattern, timeout)` returns on the first matching complete line, or a structured timeout — never a hang | P0 |
| A2 | Reads are cursor-based and resumable; a cursor remains valid until its data is aged out of the ring | P0 |
| A3 | Tool results are bounded (8KB default) with a continuation cursor when truncated | P0 |
| A4 | Binary regions are summarised as length plus hex preview rather than emitted as replacement characters | P0 |
| A5 | Repeated identical lines are collapsed with a count | P1 |
| A6 | Out-of-band events (disconnect, lease, config change) appear in every read result regardless of active filters | P0 |

### Write control

| ID | Requirement | Priority |
|---|---|---|
| W1 | Writes are classified as allow, pending-approval, or force-approval by a rule engine | P0 |
| W2 | Approval requests time out to denial (fail-safe), default 60 seconds | P0 |
| W3 | Denied and timed-out requests return a structured reason to the requester; never a silent failure | P0 |
| W4 | Approval requests show the requester, the bytes in both readable and hex form, the matched rule, and the log context immediately preceding the request | P0 |
| W5 | Destructive patterns (erase, fuse, unlock, bootloader entry) cannot be whitelisted | P0 |
| W6 | Every write, approval decision, config change, and lease is recorded and traceable to a log offset | P0 |

### Port configuration

| ID | Requirement | Priority |
|---|---|---|
| P1 | Arbitrary baud rates are supported, not only standard values | P0 |
| P2 | Configuration is per-device and persisted by USB serial number, reapplied automatically on replug | P0 |
| P3 | An open-without-touching-DTR/RTS mode prevents incidental board reset | P0 |
| P4 | Configuration changes are broadcast to all clients and recorded as events; previously recorded data is not reinterpreted | P0 |
| P5 | Undecodable output triggers a baud rate suggestion rather than being presented as data | P1 |

### Export

| ID | Requirement | Priority |
|---|---|---|
| E1 | JSONL export is lossless and round-trips to an equivalent view | P0 |
| E2 | Raw binary export is byte-exact and cannot be filtered | P0 |
| E3 | Text export is human-readable with events annotated inline | P0 |
| E4 | Ranges are selectable by wall time, sequence number, relative duration, or "since last boot" | P0 |
| E5 | GUI and CLI export share one implementation and produce identical output for identical parameters | P0 |

## Success metrics

These are the checks that decide whether v1 achieved its purpose, measured against the current `screen`-based workflow:

1. **Boot log capture rate: 100%.** Across 50 flash cycles, every bootloader banner is in the record. Baseline with a manually reopened terminal is roughly 0%.
2. **Flash cycle friction: zero manual port juggling.** The engineer never closes a viewer to flash. Measured as: number of times the log surface must be closed and reopened per day, target 0.
3. **Agent diagnosis without sleep.** An agent completes "wait for boot, read status, report" using only `wait_for`, with no `sleep` calls in its tool trace.
4. **Attributability: 100%.** For any byte written to the device during a session, the audit view answers who sent it, under which decision, and what the log looked like at that moment.
5. **Time to first log on a clean machine: under 15 minutes**, following the README, including driver and permission setup.

## Open questions

- Whether the 60-second approval timeout is the right default in practice, or whether it should scale with request type. The fail-safe direction (timeout means deny) is settled; the duration is not.
- Whether repeated-line collapsing should be configurable per client type — agents benefit from aggressive collapsing, humans sometimes need to see the raw repetition rate.
- Whether v1 should ship a minimal read-only remote mode, or hold the line at SSH forwarding.
