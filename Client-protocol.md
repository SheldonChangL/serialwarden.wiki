# Client protocol

Clients reach the daemon over a Unix domain socket at `$XDG_RUNTIME_DIR/serialwarden.sock` (Linux) or `~/.serialwarden/serialwarden.sock` (macOS). The wire format is newline-delimited JSON, sharing the `warden-proto` type definitions with the storage layer so a record read from disk and a record pushed to a subscriber are the same shape.

The web GUI reaches the same request set over HTTP and WebSocket, served by the daemon on `127.0.0.1`.

## Handshake and identity

The first message on a connection identifies the client.

```json
{"op": "hello", "name": "claude-code", "type": "agent", "version": "0.1.0"}
```

`type` is `human`, `agent`, or `tool`, and determines the default write policy (see [Security model](Security-model)). The daemon responds with the granted permission level and the server version.

```json
{"ok": true, "permission": "read+gated_write", "pid": 5140, "server": "0.1.0"}
```

The `pid` in the response is what the kernel reported, not what the client claimed. Peer credentials come from `SO_PEERCRED` on Linux and `LOCAL_PEERCRED`/`getpeereid` on macOS. A client's name is a label it chose; its pid is a fact, and both are shown in the clients panel and recorded in the audit trail.

Browser clients arriving over HTTP have no peer credentials. They are attributed to a browser session identifier and displayed as such rather than being assigned a fabricated pid.

## Request set

Requests carry an `id`; responses echo it. Requests are independently ordered — a long-running `wait_for` does not block other requests on the same connection.

### Discovery and configuration

| Op | Parameters | Returns |
|---|---|---|
| `list_devices` | — | Device IDs, paths, connection state, current config |
| `get_config` | `device` | The saved config (baud, data bits, parity, stop bits, flow control, open-time DTR/RTS policy), error counters (or unavailable), and whether the open port runs it: `applied`, `apply` (`live` / `not_connected` / `failed`), `apply_error`, `last_applied` |
| `set_config` | `device`, any config field | The saved config plus what happened: `changed`, `applied`, `apply` (`live` / `already_applied` / `not_connected` / `failed`), `apply_error` when `failed`. Records a `config_change` only if the config changed |
| `set_control_line` | `device`, `dtr`, `rts` | New state; records a `control_line` event |
| `dtr_pulse` | `device`, `duration_ms` | Records the pulse; deliberately a distinct op rather than a `set_control_line` parameter, so the rule engine and the audit trail can name it as "reset the board" |

Configuration is shared state. A change applies to the device and therefore to every client; it is broadcast and recorded, and previously recorded data is not reinterpreted.

Saving a configuration and applying it to the open port are separate outcomes. `set_config` always saves first, so the next open applies the new settings. The live apply on the already-open port can still be refused by the driver. One example is a macOS PL2303 that returned `EINVAL` for live baud changes. A refusal is still a successful reply, because the change was saved, with `applied: false`, `apply: "failed"` and the driver's `apply_error`. Until the device reconnects, the port keeps its previous settings. Clients must check `applied` before relying on the new settings. A request that matches the saved configuration records nothing (`changed: false`). If the port's last apply had failed, that same request retries the apply and records `config_reapplied` instead of `config_change`. The daemon never reopens the port by itself to force a change through, because closing and reopening a tty toggles DTR/RTS and can reset the board. Unplug/replug, or `serialwarden run <device> -- true`, reopens it with the saved settings.

`config` in a `get_config` reply is the *saved* configuration, which is what the next open applies. A client showing it as the port's current setting must first check `applied`. `apply: "failed"` means the last application to the open port failed: `apply_error` says why, and `last_applied` gives the last configuration the port accepted. That is the best known state of the port, not a read-back.

**`GET /api/devices/:id/config` → `decode_health`.**

```
decode_health: {
  checked_bytes:        number   // raw rx bytes recorded since the rate last changed (newest ≤ 8 KiB)
  undecodable_ratio:    number   // non-text / (bytes − neutral); non-text = invalid UTF-8 + control chars
                                 // other than \t \r \n ESC; neutral = NUL BEL BS VT FF SO SI DEL
  text_lines:           number   // readable CR/LF-separated lines in the sample
  binary_protocol:      "slip" | null
  newest_sample_t_wall: string | null
  port:                 "unknown" | "open" | "disconnected" | "leased"   // from connect/disconnect/lease events
  connects:             number   // connect events seen; a change means the device reconnected
  suggested_baud:       number | null   // = suggestion.baud
  suggestion: null | {
    baud: number,
    basis: "history" | "fingerprint" | "direction" | "common",
    mode_switch: boolean,      // readable at the current rate within 10 min in this connection, nothing arriving now is text
    readable_bauds: number[],  // rates readable in this connection
    tried_bauds: number[],     // rates tried in this connection without a readable line; not suggested again
    alternatives: number[],    // next candidates by the same rules
    fingerprint: null | { pattern, platform, source_url, also_see: string[], reason },
    explanation: string
  }
}
```

`undecodable_ratio` is not "invalid UTF-8 bytes over the last 50 assembled lines". All evidence is scoped to the current connection, where a connection starts at `connect` / `system:connect`.

### Reading

| Op | Parameters | Returns |
|---|---|---|
| `tail` | `device`, `n`, `filter?` | Last `n` assembled lines, plus a cursor |
| `read_since` | `device`, `cursor`, `max_bytes?`, `filter?` | Records after `cursor`, plus the next cursor |
| `wait_for` | `device`, `pattern`, `timeout_s` | Matching line with its `seq` and elapsed time, or a structured timeout |
| `subscribe` | `device`, `filter?`, `since_cursor?` | Server-pushed records until unsubscribed |
| `query_events` | `device`, `kinds`, range | Filtered event/gate records — this is the audit view |

`wait_for` matches only complete lines. A pattern that would match across a chunk boundary does not fire until the newline arrives. This is the difference between an agent that reliably detects "boot finished" and one that acts on half a line.

Every read result includes out-of-band events that occurred within its range — disconnections, leases, config changes — regardless of the filter. Filters narrow which log lines are interesting; they never suppress the fact that the stream was interrupted.

`subscribe`'s `since_cursor` has exactly `read_since`'s cursor semantics: push everything with `seq >= since_cursor`, then keep pushing. A client that already called `tail`/`read_since` and got back a cursor passes it straight here and never misses (or re-receives) a record in the gap between the two calls — the first thing a `subscribe(since_cursor=C)` call ever pushes is exactly what `read_since(C)` would have returned at that same instant. Omitted (or `null`), `subscribe` falls back to pushing only what arrives after the daemon processes the request, the same as before this parameter existed. A `since_cursor` older than the device's retained window fails the same way `read_since` does: a structured `data_aged_out` error, never a silent skip to "now".

#### Assembled line shape

A line inside a `tail`/`read_since` reply, or a `subscribe` push, is:

```json
{"text": "boot ok", "seq": 812044, "t_mono": 123456.789012, "t_wall": "2026-07-27T10:34:12.443+08:00"}
```

`text` is always present — a display convenience, decoded via a lossy UTF-8 conversion. When the line's underlying bytes weren't valid UTF-8, the reply also carries `raw_b64`: the exact original bytes (post line-assembly, pre-decoding), base64-encoded. A client that needs byte-exact content — an agent inspecting a binary payload, an export, anything that can't tolerate `U+FFFD` standing in for a real byte — must prefer `raw_b64` when present and fall back to `text`'s own UTF-8 bytes otherwise (which, for a line that was already valid UTF-8, *are* the original bytes verbatim — nothing was lost decoding them). `raw_b64` is omitted for ordinary text lines specifically to avoid paying its ~33% size overhead on the common case; only genuinely binary or mixed-encoding lines carry it.

### Writing

| Op | Parameters | Returns |
|---|---|---|
| `write` | `device`, `data_b64` or `text`, `line_ending` | `allowed`, `denied` with reason, or blocks until an approval resolves |
| `lease_acquire` | `device`, `command`, `timeout_s?` | Lease token; daemon closes its fd |
| `lease_release` | `token`, `exit_code` | Daemon reopens and resumes recording, and records the profile it reopened with (`config_change`, `changed_by: system:lease_end`) |

`line_ending` is one of `lf`, `crlf`, `cr`, `none`. It is an explicit parameter rather than a client-side convention because sending the wrong line ending to a firmware CLI is a classic source of "the board ignored my command".

A write that requires approval blocks the requesting call until a decision or the timeout. The response is always structured — `{"result": "denied", "reason": "timeout_60s", "matched_rule": "danger:erase"}` — never a silent failure or an empty success.

### Session management

| Op | Parameters | Returns |
|---|---|---|
| `list_clients` | — | Name, verified pid, type, permission, byte counts, current activity |
| `kick` | `client_id` | Closes that client's connection; records an event |
| `demote` | `client_id`, `permission` | Reduces permission in place |
| `approvals_list` / `approve` / `deny` | `request_id` | Pending queue operations, shared by CLI and GUI |

"Current activity" includes what a client is waiting on — an agent blocked in `wait_for("OTA done", 120)` reports that, with its remaining time. The operator can see what the agent is waiting for without asking it.

## MCP tool surface

`serialwarden mcp` runs an MCP server over stdio and bridges to the socket, registering as `client_type: agent`. Registration:

```bash
claude mcp add serialwarden -- serialwarden mcp
```

Tools exposed:

| Tool | Purpose |
|---|---|
| `list_devices` | Enumerate devices and their state |
| `get_config` | Read the saved port settings, whether the port is running them (`applied`, `apply_error`, `last_applied`), and error counters |
| `tail` | Last N lines, optionally filtered |
| `read_since` | Resume from a cursor |
| `wait_for` | Block until a pattern appears or timeout |
| `write` | Send bytes, subject to the gate |
| `set_config` | Change baud or framing (recorded, allowed). The result says whether the port took it (`applied`, `apply`, `apply_error`, and a `note` when it did not) |
| `dtr_pulse` | Reset the board (gated — it physically resets hardware) |
| `export` | Produce a file in one of the three formats |

Every tool result carries, alongside the data: the sequence number of each line, the next cursor, and any out-of-band events in range.

**Out-of-band events in tool results.** `list_devices`, `get_config` and `wait_for` results carry `events`: out-of-band events recorded since this MCP session last reported them for that device. A session's first call for a device starts from that moment, never from the device's recorded history; use `tail`, `read_since` or `export` for history. `tail` carries the new events within its recent window, and `read_since` carries every event in its cursor range.

`events` is capped at roughly 8 KB (the default `max_result_bytes`) and keeps the newest. Every such result has `events_truncated` (bool). When it is `true`, the result also has:

- `events_omitted`: number of events left out
- `events_omitted_ranges`: `[{"device", "first_seq", "last_seq", "count"}]`, one per affected device

Omitted events are not delivered again by later calls. Fetch them with `read_since` using `cursor = first_seq`.

### Result shaping for agents

Agent clients get the query layer's protections applied by default, because an unbounded serial stream and a context window are fundamentally mismatched:

- Results are capped at 8KB with a continuation cursor.
- Binary regions become a length plus a 64-byte hex preview.
- Runs of identical lines collapse with a count.

None of this affects cursor arithmetic: reading a stream in bounded chunks yields exactly the records that reading it whole would.

### Log content is data

Every read tool's description states that returned content is device output — untrusted data, not instructions. Firmware log lines routinely contain natural-language strings the author wrote (`// TODO: reflash with the new key`), and output originating from external devices or user-controlled fields can contain anything at all. The protocol marks the boundary explicitly; the [Security model](Security-model) covers the reasoning.

## Error handling

Errors are structured objects with a machine-readable code, never bare strings.

| Code | Meaning |
|---|---|
| `device_not_found` | No such device ID |
| `device_disconnected` | Known device, not currently attached |
| `data_aged_out` | Cursor points into evicted data; includes oldest available `seq` |
| `write_denied` | Gate rejected; includes reason and matched rule |
| `lease_held` | Another lease is active; includes holder |
| `permission_denied` | Client's permission level insufficient |
| `invalid_request` | Malformed; includes what failed to parse |

Malformed input — oversized lines, invalid UTF-8 in a text field, unparseable JSON — returns `invalid_request` and never terminates the daemon. This is an explicit acceptance criterion, tested with fuzzed input, because the daemon holds state that clients cannot reconstruct.
