# Architecture

## Shape of the system

One long-lived daemon owns every serial device it manages. Clients — the web GUI, the CLI, an MCP bridge for agents, and leased subprocesses — attach over a Unix domain socket. Nothing except the daemon ever opens the device node.

```mermaid
flowchart TB
  DEV["/dev/cu.usbserial-1420"] --> D
  subgraph D["serialwardend"]
    IO["Port I/O<br/>termios, DTR/RTS"]
    REC["Recorder<br/>JSONL segments + ring"]
    QRY["Query layer<br/>cursors, filters, collapsing"]
    GATE["Write gate<br/>rule engine + approvals"]
    IO --> REC --> QRY
    GATE --> IO
  end
  QRY --> UDS(["Unix domain socket"])
  GATE --- UDS
  UDS --> GUI["Web GUI<br/>axum + WS"]
  UDS --> CLI["CLI<br/>tail, write, export"]
  UDS --> MCP["MCP bridge<br/>agent tools"]
  UDS --> LEASE["Lease<br/>esptool, openocd"]
```

The daemon is a single process with one task per device plus a shared query and gate layer. It is not a supervisor of per-device subprocesses; concurrency is `tokio` tasks within one address space, which keeps the event stream trivially consistent — there is exactly one writer per device stream.

## Process and lifecycle model

The daemon runs as a user-level service (launchd agent on macOS, systemd user unit on Linux) and starts at login. It polls for device presence at 200ms intervals; when a known or new device appears it opens it, applies the stored per-device profile, and begins recording. No client involvement is required at any point — this is what makes requirement C1 (boot log capture) achievable.

Device identity is derived from USB VID:PID plus serial number, falling back to the device path when USB metadata is unavailable (a raw UART on a GPIO header, for instance). Identity is deliberately not the device node: `ttyUSB0` becoming `ttyUSB1` after a replug must not read as a different board, and on macOS the `/dev/cu.*` node is always used rather than `/dev/tty.*`, which blocks on DCD.

Polling rather than platform event APIs (IOKit on macOS, udev/netlink on Linux) is a deliberate v1 simplification: 200ms of latency is well inside the 300ms budget, and one polling implementation covers both platforms. Event-driven detection is a v2 optimisation, not a correctness fix.

## Data flow

Bytes read from the port are appended to the event stream as `rx` records without waiting for line boundaries. This matters for crash behaviour: a partial line held in memory awaiting a newline is a partial line lost when the daemon dies. Line assembly happens in the query layer, where it can be redone, rather than in the recorder, where it cannot be undone.

Everything else that happens to the device — a config change, a disconnect, a lease starting, a write being sent, an approval being denied — is appended to the *same* stream, interleaved in true time order. There is no separate audit log, no separate event log. This single-stream decision is what makes several features nearly free:

- The audit view is a filtered query, and "jump to the log at that moment" is just the record's own sequence number.
- Export needs no join across stores.
- A human and an agent can cite the same sequence number and mean the same thing.
- Causality is directly readable: a `tx` record followed by `rx` records is the response to that write, without inference.

## Key decisions and rationale

### Lease versus PTY passthrough

Existing tools (`esptool`, `openocd`, `stm32flash`) speak to device nodes, not to our API. Two ways to accommodate them:

**PTY passthrough** — present a synthetic `/dev/ttys00N` and forward bytes. Data forwarding is easy, but DTR/RTS control lines do not automatically traverse a PTY, and `esptool`'s bootloader entry depends on precise DTR/RTS timing. On Linux this can be handled by intercepting `TIOCMSET`; macOS PTY ioctl support is incomplete enough that a faithful implementation is not realistic.

**Lease** — `serialwarden run -- esptool write_flash ...` closes the daemon's fd, spawns the subprocess against the real device, and reclaims the port when it exits. Recording pauses for the duration and the gap is written into the stream as a bounded event.

v1 uses lease. It is simpler, works identically on both platforms, and is *more honest*: the gap genuinely exists, and marking it explicitly is better than a passthrough that might silently reorder or drop control-line semantics. An agent reading across a lease boundary sees an event telling it the stream was interrupted, and cannot mistake post-flash boot output for a continuation of pre-flash state. PTY passthrough is deferred to v2, Linux first.

### JSONL segments rather than a database

The stream is append-only, read mostly by sequential scan within a range, and needs to survive `kill -9`. That is a log file, not a database.

Segments are 64MB, named by starting sequence number, with a total-size ring (2GB default) that evicts whole oldest segments. Records are JSON objects, one per line, with byte payloads base64-encoded. Fsync runs once per second.

The properties this buys: `grep` works on the raw files; a truncated final line after a crash is detectable and discardable without corrupting anything before it; export is close to a file copy; and there is no schema migration story to maintain. At serial data rates — a few MB/s at the very top end — the encoding overhead is irrelevant. An embedded database would add a dependency, a corruption-recovery story, and no benefit at this scale.

The cost is that base64 inflates binary payloads by a third and JSON parsing is slower than a binary format. Both are acceptable, and both are revisitable behind the query layer without changing any client.

### Unix domain socket rather than TCP or HTTP for the control plane

Peer credentials are the reason. `SO_PEERCRED` on Linux and `LOCAL_PEERCRED`/`getpeereid` on macOS let the daemon learn a connecting client's real pid and uid from the kernel. A client's self-reported name is a label; its pid is a fact. The clients panel shows both, and the audit trail records both — which is what makes "did the agent just send something that bricked the board?" answerable rather than a matter of trust.

The web GUI is served over HTTP/WebSocket from the same daemon, bound to `127.0.0.1` only. That path loses peer credentials, so browser clients are attributed to the browser session rather than to a pid; this is noted in the clients panel rather than papered over.

### Rust

The work is termios, ioctls, control lines, non-blocking I/O, and a service that must not die. Rust gives direct control at that layer, a single static binary with embedded web assets (no runtime, no `node_modules` on a lab machine), and a mature async story via `tokio`. The `serialport` crate already handles the platform-specific baud-setting paths including macOS `IOSSIOSPEED` for arbitrary rates.

Go was the serious alternative and would work; the ioctl-level code is more awkward there, and single-binary asset embedding is a wash. The decision is not load-bearing for the architecture — the daemon boundary is a socket protocol, so a rewrite of any single component is contained.

## Platform differences

These are the places where macOS and Linux genuinely diverge, and how each is handled:

| Concern | Linux | macOS | Approach |
|---|---|---|---|
| Device node | `/dev/ttyUSB*`, `/dev/ttyACM*` | `/dev/cu.*` (never `/dev/tty.*`, which blocks on DCD) | Per-platform enumeration; `cu` enforced on macOS |
| Arbitrary baud | `BOTHER` termios2 | `IOSSIOSPEED` ioctl | Handled by `serialport` crate; verified on real hardware in T1.3 |
| Error counters | `TIOCGICOUNT` gives framing/overrun/parity | No equivalent ioctl | Reported where available; explicitly marked **unavailable** on macOS rather than displayed as zero |
| Peer credentials | `SO_PEERCRED` | `LOCAL_PEERCRED` / `getpeereid` | Abstracted behind one function; both tested |
| Permissions | `dialout` group, udev rules | Driver install (CH340, CP210x) | Detected on open failure; error message names the specific fix |
| Service | systemd user unit | launchd user agent | `serialwarden service install` writes the right one |
| Desktop notification | `notify-send` | `osascript` | Best-effort; failure never blocks the approval flow |

The macOS error-counter gap is worth calling out as a design principle rather than a limitation: showing `framing 0` on a platform that cannot measure framing errors would actively mislead, because a zero there is exactly the signal an engineer uses to rule out a baud mismatch. Unavailable is displayed as unavailable.

## Failure modes and how the design responds

| Failure | Response |
|---|---|
| Daemon killed (`kill -9`) | Up to 1s of data lost (fsync window). On restart, the trailing partial line is discarded and a recovery event recorded. |
| Device unplugged | Read error triggers a `disconnect` event; the poller resumes searching. On return, a `connect` event. No client sees a continuous stream across the gap. |
| Leased subprocess crashes or hangs | Port reclaimed within 1s of subprocess exit; `--lease-timeout` bounds hangs. A lease left over from a daemon crash is detected and reclaimed at startup. |
| Ring evicts data a client still holds a cursor into | Query returns an explicit "data aged out" error, never empty data. |
| Client floods writes | Per-client write rate limiting; the gate is the choke point, so this is enforced in one place. |
| Approval pending with nobody watching | Times out to denial at 60s. Fail-safe direction is fixed; the duration is configurable. |
| Undecodable output (wrong baud) | Decode failure ratio is computed and surfaced as a suggestion. Data is still recorded raw — the bytes are correct, only the interpretation is wrong, and a later baud change must not require re-recording. |

## What is deliberately absent

No plugin system, no scripting engine, no protocol decoders, no database, no authentication layer. Each of these is a plausible future addition and each would, added now, expand the surface that must be correct before the core promise — you never lose the boot log, and every write is attributable — is proven on real hardware.
