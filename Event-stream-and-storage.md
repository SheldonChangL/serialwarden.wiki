# Event stream and storage

Everything that happens to a device goes into one append-only stream: bytes received, bytes sent, configuration changes, disconnections, leases, and gate decisions. There is no separate audit log. This page specifies the format and the guarantees.

## Record schema

One JSON object per line. Every record carries a sequence number and both clocks.

```json
{"seq": 812044, "t_mono": 123456.789012, "t_wall": "2026-07-27T10:34:12.443+08:00", "kind": "rx", "data_b64": "SSAoODQpIHN0YXR1czogdXB0aW1lIDg0cwo="}
```

| Field | Type | Notes |
|---|---|---|
| `seq` | u64 | Monotonic per device, never reused, gap-free. This is the cursor. |
| `t_mono` | f64 | Seconds from a monotonic clock. Use this for intervals — immune to wall-clock adjustment. |
| `t_wall` | RFC 3339 | Human-facing display and range selection. |
| `kind` | enum | `rx`, `tx`, `event`, `gate` |
| `data_b64` | string | Present on `rx` and `tx`. Base64 of the raw bytes; never a decoded string. |

Timestamps are applied at the moment the daemon reads from the port. They measure host-side arrival, not device-side emission, and USB buffering (an FTDI latency timer defaults to 16ms) can coalesce packets. The daemon does not claim precision it does not have — this limitation is documented rather than hidden, and the Linux `latency_timer` sysfs tuning is described in the setup docs.

### rx

Raw bytes as read. Chunks are written as they arrive, without waiting for line boundaries. A partial line buffered in memory awaiting a newline is a partial line lost when the process dies, so line assembly is deferred to the query layer where it can be redone.

### tx

Bytes sent to the device, with attribution.

```json
{"seq": 812046, "t_mono": 123458.001, "t_wall": "...", "kind": "tx",
 "data_b64": "c3RhdHVzCg==",
 "client": "claude-code:5140", "client_type": "agent",
 "gate": "whitelist:^status$"}
```

`client` is already the kernel-verified `name:pid` pair (`SO_PEERCRED`/
`LOCAL_PEERCRED`, not a client-supplied field) — there is no separate
`client_pid` field. `gate` is a single string carrying its own full detail
rather than an enum plus a companion field: `human_rw` for an operator's
direct (ungated) write, `whitelist:<pattern>` for a rule an agent's write
matched immediately, or `approved_by:<name:pid>` for one a human approved
out of the pending queue — there is no separate `approved_by` field either;
when present, it's the trailing component of `gate` itself. A whitelisted or
human write gets no separate `gate`-kind record at all (see below) — this
`tx` record's own `gate` field *is* its complete audit trail.

### event

Out-of-band facts about the device or the session.

```json
{"seq": 812045, "kind": "event", "event": "lease_start", "client": "esptool", "pid": 5311,
 "command": "esptool.py write_flash 0x0 firmware.bin"}
```

| `event` | Additional fields |
|---|---|
| `connect` / `disconnect` | `device_id`, `path`, `reason` |
| `config_change` | `old`, `new` (baud, data bits, parity, stop bits, flow control), `changed_by`, `applied` (bool), `apply` (`live` / `not_connected` / `failed`), `apply_error` (string, only when `failed`) |
| `config_reapplied` | `config`, `changed_by`, `applied`, `apply`, `apply_error` — recorded when an unchanged `set_config` retried a failed live apply |
| `control_line` | `dtr`, `rts`, `client` |
| `lease_start` / `lease_end` | `client`, `pid`, `command`, `exit_code`, `duration_ms` |
| `client_connect` / `client_disconnect` | `client`, `client_type`, `pid` |
| `kick` / `demote` | `target`, `by` |
| `recovery` | `discarded_bytes` — written at startup after an unclean shutdown |

Every time the daemon opens the port, it records the saved profile it applied. The record is a `config_change` with `old: null`. Its `changed_by` is `system:connect` on a (re)connect, or `system:lease_end` when the daemon takes the port back after a lease (appended after `lease_end`). `applied`, `apply` and `apply_error` describe baud and framing. If the profile asserts DTR/RTS and the driver refused, the record also carries `control_line_error`. That refusal does not make `applied` false.

Out-of-band events are always included in query results regardless of active filters. A filter is for narrowing which log lines you care about, never for hiding the fact that the device disconnected in the middle of them.

### gate

Write requests and their outcomes, including the ones that never reached the device.

```json
{"seq": 812047, "kind": "gate", "action": "deny", "reason": "timeout_60s",
 "request_seq": 812040, "client": "claude-code",
 "data_b64": "Zmxhc2hfZXJhc2UgMHgwIDB4MTAwMDAwCg==",
 "matched_rule": "danger:erase"}
```

`action` is one of `request`, `deny`, `approve` in practice. There is deliberately no `allow`: an immediately-whitelisted or human write never gets a `gate`-kind record at all, since the eventual `tx` record's own `gate` field (see above) already *is* that write's audit trail — writing a second record would only duplicate it. A denied request keeps its full payload — knowing exactly what an agent tried to send is the point.

## Storage layout

```
~/.local/share/serialwarden/            (or ~/Library/Application Support/serialwarden/)
  devices/
    usb-1a86_7523_A5069RR4/
      profile.json                    port settings, persisted per device
      segments/
        000000000000.jsonl            named by starting seq
        000000524288.jsonl
        000001048576.jsonl            current, open for append
      index.jsonl                     seq → (segment, byte offset) checkpoints
```

Segments are 64MB. A per-device total-size ring (2GB default) evicts whole oldest segments; partial-segment trimming is not done, so eviction is a single unlink and the remaining data stays contiguous.

The index records a checkpoint every few thousand records, mapping sequence number to a byte offset within a segment. Seeking to an arbitrary `seq` means binary-searching the checkpoints and scanning forward from the nearest one — enough for interactive range queries without maintaining a real index structure.

## Guarantees

**Durability.** Fsync runs once per second. Data loss on `kill -9` is bounded by that window, and the acceptance criterion for the recorder is explicit: kill at any point, restart, and lose no more than one second.

**Crash recovery.** JSONL makes an unclean shutdown self-healing. At startup the last line of the newest segment is parsed; if it fails, it was a partial write and is truncated. A `recovery` event records how many bytes were discarded. Everything before that line is intact by construction — this is the main reason for a line-delimited text format over a binary one.

**Byte fidelity.** `rx` payloads are the bytes as read, never normalised, re-encoded, or line-ending-converted. The `bin` export path concatenates them and is required to hash-match the source. Decoding to text happens only at display time, and a later baud rate change reinterprets nothing that was already recorded.

**Sequence integrity.** `seq` is gap-free and monotonic per device. A gap would be indistinguishable from data loss, so the recorder allocates sequence numbers under the same lock that appends.

## Cursors

A cursor is a sequence number. `read_since(cursor, max_bytes)` returns records after it plus the next cursor to use. `subscribe(since_cursor)` accepts the same cursor to resume a push stream exactly where an earlier `tail`/`read_since` call left off, with no gap and no duplicate in between (see [Client protocol](Client-protocol)).

Cursors remain valid until the ring evicts their data, at which point queries return an explicit `data_aged_out` error carrying the oldest available sequence number. They never return empty results for aged-out ranges — an agent resuming after a long pause must be able to distinguish "nothing new happened" from "you missed 40 minutes".

Truncation and repeated-line collapsing operate on the returned view, never on cursor arithmetic. Reading a stream in chunks with cursors always yields exactly the same records as reading it whole, regardless of how the view was compressed for presentation.

One `rx` record often completes several lines, and they all carry that record's `seq`, but a cursor can only point at a record. So a capped `read_since` page always ends on a record boundary: it never returns some of a record's lines and leaves the rest for the next page. A single record larger than the cap is returned whole, over the cap, so that paging always makes progress.

## Query layer

Reads pass through transformations that exist so a display surface — a terminal, a browser, or an agent's context window — is not overwhelmed by a firehose. The same code serves all three.

**Line assembly.** Chunks are joined into lines. A trailing incomplete line is marked as such and never matched by `wait_for`, which is what prevents the classic partial-read bug where `Temp: 25` matches before `.7 C` arrives.

**Line-ending detection (read side).** The write side has always let a client choose `lf`/`crlf`/`cr`/`none` (see [Client protocol](Client-protocol)'s `write` op). Until issue #52, the read side didn't: line assembly only ever recognized `\n` as a terminator (stripping a preceding `\r` for CRLF), so a device that terminates every line with a bare `\r` and never sends `\n` at all — not rare in embedded/RTOS printf implementations, e.g. the Realtek RTL8735B this issue was filed against — never completed a single line. Two consequences followed directly: `wait_for` could never match anything on such a device (its core "wait for a completed line" primitive had nothing to wait for), and the growing unterminated buffer had no bound.

Line assembly now recognizes three conventions and auto-detects which one a device uses, per device:

- **LF** — `\n` terminates a line; an immediately preceding `\r` is stripped too, so this same mode already covers CRLF.
- **CR-only** — a bare `\r` terminates a line; an immediately following `\n` is swallowed too (relevant if this mode is pinned explicitly on a device that's actually CRLF — see below).

Detection watches the byte stream as it arrives and resolves permanently the first time either of these fires:

- The first `\n` byte ever seen resolves **LF** immediately. This is deliberately asymmetric with the CR rule below: an actual `\n` is unambiguous proof the device uses `\n` at all, and LF-mode's own preceding-`\r` handling already covers CRLF, so there's nothing left to disambiguate once `\n` shows up even once.
- Two bare `\r` bytes seen with no `\n` yet resolves **CR-only**. Two, not one — a device that happens to prefix its very first line with a single stray `\r` (e.g. a boot-time cursor reset) but is genuinely LF-terminated must not be misdetected from that single sample.
- Failing both within a small bounded probe window, detection is forced to a decision anyway (CR-only if any `\r` was seen at all, otherwise the legacy LF default) — so detection is always bounded and never defers a decision forever, even against a device that emits neither byte for a long stretch.

Once resolved, a device's convention is treated as fixed for as long as its query state stays alive (i.e. across reconnects, since query state is cached per device) — real firmware uses one convention for its whole session, and re-detecting mid-stream would just add a class of "did it flip conventions or did we misdetect" bugs with no real device to justify the complexity. A device whose stream is genuinely ambiguous, or that needs to skip the detection probe entirely, can have its convention pinned explicitly per device, stored alongside its other remembered settings (baud, etc.) — the same "the daemon remembers what this device needs" model already established for port configuration.

Half-line semantics are unaffected by any of this: regardless of which convention is active, an in-progress line with no terminator yet is still never a candidate for `wait_for`, never returned by `tail`/`read_since`, and never subject to a filter — see the paragraph above.

**Partial-buffer cap.** Independent of which convention is active (or even not yet decided), an in-progress line has a hard byte cap. Crossing it forces whatever's accumulated out as one line anyway — marked so a consumer can tell it wasn't a real terminator — rather than growing the in-memory buffer without bound. This is a safety net, not a normal code path: real log lines are nowhere near this size; it exists for a device that never sends a terminator at all (e.g. a truly binary/framed protocol misidentified as a line-oriented one).

**Byte fidelity carries through assembly.** An assembled line keeps its exact original bytes internally, not just a lossy-decoded string — the recorder's "bytes, not characters" guarantee would otherwise quietly end at the query layer. `text` (a lossy UTF-8 decode, for display and `wait_for`'s own regex matching) is a convenience derived from those bytes, never the only copy of them. On the wire, a line whose bytes aren't valid UTF-8 carries both: `text` for display, and `raw_b64` — the exact original bytes, base64-encoded — for anything that needs byte-exactness. A line that's already valid UTF-8 omits `raw_b64`, since `text`'s own bytes already are the original ones verbatim; this keeps the common case (ordinary text log lines) free of the ~33% base64 overhead. See [Client protocol](Client-protocol)'s "Assembled line shape" for the exact wire fields.

**Binary detection.** A region whose proportion of invalid UTF-8 crosses a threshold is presented as a length plus a hex preview of the first 64 bytes rather than as replacement characters. Raw bytes remain available on request (via `raw_b64` on the assembled line itself, since not every consumer wants to unconditionally pay the encoding cost) and in `bin` export.

**Repeated-line collapsing.** Three or more consecutive identical lines collapse to one line plus a count and a time range.

**Filtering.** Regex over assembled lines. Out-of-band events bypass filters, always.

**Bounding.** For agent clients, results are capped (8KB default) with a continuation cursor.

## Export formats

All three share one implementation; the CLI and the GUI are both callers, and their outputs are required to be byte-identical for identical parameters.

| Format | Content | Guarantee |
|---|---|---|
| `jsonl` | The stream as stored | Lossless; replays to an equivalent view |
| `txt` | `timestamp content` per line; events prefixed `# `; binary annotated `# [96 bytes binary] <hex>` | Human-readable |
| `bin` | `rx` payloads concatenated, nothing else | Byte-exact; hash-matches the source |

`bin` cannot be filtered. A filtered byte stream would be a plausible-looking file that silently is not what the device sent, and feeding that to a protocol decoder produces confident nonsense — the same failure mode this project exists to prevent.

Ranges are selected by wall time (`--from`/`--to`), sequence number, relative duration (`--last 10m`), or `--boot` for the most recent boot marker to now. A range extending into evicted data produces a warning and a truncated result, never a silent partial.
