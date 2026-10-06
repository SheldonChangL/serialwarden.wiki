# UX design

Five surfaces: the main log view, the port settings popover, the approval card, the clients panel, and the audit panel. The GUI is served by the daemon at `127.0.0.1` and opened in a browser — no separate install, and a board attached to a lab machine is reachable through SSH forwarding without a different code path.

## Principles

**Device data and system events are visually distinct.** Bytes from the board render in monospace on the plain surface. Broker-generated events — lease gaps, collapsed repeats, TX echoes, config changes — render in sans-serif with a coloured band. The distinction is structural in the stream (`kind: rx` versus everything else), not a styling flourish, and it is the same boundary the [Security model](Security-model) draws between data and instruction.

**Gaps are shown, never smoothed.** A lease window, a disconnection, or evicted data appears as an explicit marker with its duration. A log that silently splices across a 46-second flash is a log that will produce a wrong conclusion.

**Uncertainty is labelled.** Where a platform cannot supply framing and overrun counters, the UI says unavailable rather than displaying zero — because a zero there is exactly the signal an engineer uses to rule out a baud mismatch.

**Every write is visible to everyone.** Commands sent by the operator, by an agent, or by a leased tool all appear inline in the log with their originator. Nobody has a private channel to the device.

## Main log view

```
┌──────────────────────────────────────────────────────────────────┐
│ ● esp32-devkit  cu.usbserial-1420 ▾   115200 · 8N1 ▾   ● recording│  status bar
│                                          ⧉ 3 clients   ⏱   ⚙     │
├──────────────────────────────────────────────────────────────────┤
│ ▏      ▐████▌              ▏  ▏                                ▎ │  timeline
│ 10:24              10:29                          10:34 · now     │
├──────────────────────────────────────────────────────────────────┤
│ [regex filter                    ]  Δ timestamps  HEX   ⏸ paused │  controls
├──────────────────────────────────────────────────────────────────┤
│ 10:31:58.104  I (312) wifi: connected, ip 192.168.1.44           │
│ 10:31:58.322  I (530) sensor: init ok, 4 channels                │
│ ▌ 10:32:01 – 10:32:47  esptool held the port (flashing)          │  event band
│ 10:32:47.910  ets Jul 29 2019 rst:0x1 (POWERON_RESET)            │
│ ▌ E (4102) sensor: read timeout · repeated 4,213× — expand       │  collapsed
│ 10:34:11.870  96 bytes of binary · view as hex                   │
│ ▌ TX · claude-code (agent)  status␊         whitelist            │  tx echo
│ 10:34:12.443  status: uptime 84s, heap 182KB   wait_for matched  │
│ 10:34:15.001  +2.3s  fw v2.4.1-rc2 (a3f19c2)                     │  gap chip
│                  ⌄ 128 new lines — resume following              │
├──────────────────────────────────────────────────────────────────┤
│ RW  [command                       ] LF ▾  HEX   Send            │  write bar
├──────────────────────────────────────────────────────────────────┤
│ framing 0 · overrun 0 · offset 8,412,022    recording since 09:12│
└──────────────────────────────────────────────────────────────────┘
```

### Follow and pause

Scrolling up pauses following automatically; new output accumulates behind a pill at the bottom showing the count. Clicking it returns to the tail.

This is the highest-frequency interaction in the product and the one existing tools get wrong most visibly — being scrolled away from the tail while reviewing history, only to have the view yanked back by new output, is the daily complaint about `screen`.

### Timestamps

Three modes: absolute wall clock, relative to session start, and delta between lines. When the interval between two lines exceeds a threshold, a `+2.3s` chip appears inline regardless of mode, because a long pause is a finding even when reading absolute times.

Precision is host-side arrival, not device emission. USB buffering distorts it; the setup documentation says so and describes the Linux `latency_timer` tuning rather than implying accuracy the data does not have.

### Density controls

Repeated lines collapse with a count and time range, expandable in place. Repeated-line collapsing operates on the display only — the underlying records are untouched and exports are unaffected. Binary rows are handled differently:

**Binary rows show their bytes.** A binary row of 32 bytes or fewer shows its hex inline, with no click: `08:49:47.423  08 88 8f 08 3e 06 81 e6 c4 08`. A longer row collapses to `N bytes of binary · view as hex` and expands on click, previewing the first 64 bytes per line. Adjacent binary fragments (no text row, event or gap between them, within 20 ms) are shown as one run with `· N fragments`; hovering lists each fragment's seq, time and size, and the run's first fragment sets its timestamp. The CLI and MCP still report each fragment as its own line. A merged run is one display row only.

A trailing CR/LF in a `tx` record does not make it binary; it is shown escaped (`ATS?\r`).

**Why.** The earlier spec hid every binary row behind a click because 96 bytes of hex in one line looks bad. That rule was written for the long case and applied to the short one: a 1-byte row has nothing to hide, so collapsing it saved no space and cost a click per row. It fails exactly when it matters, because a screen full of binary is usually a wrong baud rate, and recognizing that needs the bytes themselves (rows nearly identical, a regular rhythm), which the CLI always showed. Fragments are merged because the daemon splits a read at every CR/LF byte, so one burst arrives as rows of 1, 4 and 6 bytes that are transfer artifacts, not events. Bursts further apart than 20 ms stay separate rows on purpose: their similarity to each other is the signal. Do not change the 32-byte threshold or the merge rule back to "binary is always collapsed" without re-reading issue #48.

### Status bar

The device chip carries a connection dot and both the friendly name and the current path. The config chip (`115200 · 8N1`) opens the settings popover. Error counters live in the footer, permanently visible: they read zero almost always, and the moment they move, the first hypothesis should be baud rate or cabling — not firmware.

## Port settings popover

Opened from the config chip.

```
┌─ Baud rate ────────────────────────────┐
│ [Custom…          ▾]  [74880        ]  │
│ ⓘ 92% of recent output failed to       │
│   decode — baud may be wrong. This     │
│   chip commonly boots at 74880.        │
├─ Frame ────────────────────────────────┤
│ Data [8▾]   Parity [None▾]   Stop [1▾] │
│ Flow control [None▾]                   │
├─ Control lines (may reset the board) ──┤
│ [●──] DTR asserted   [──●] RTS released│
│ ☑ Don't touch DTR/RTS when opening     │
├────────────────────────────────────────┤
│ [Apply]  Broadcast to all clients and  │
│ recorded. Remembered for A5069RR4.     │
└────────────────────────────────────────┘
```

Three things distinguish this from a conventional terminal's settings dialog:

**Settings are shared state.** There is one port; a baud change affects every client. Applying broadcasts to all of them and writes a `config_change` event into the stream. Data recorded before the change keeps its original interpretation — nothing is retroactively re-decoded, and the event line in the log carries a one-click revert.

**Settings follow the device.** Profiles are keyed by USB serial number and reapplied on replug. The daily irritation of resetting baud every time a terminal reopens simply stops happening.

**Control lines are separated from data settings.** DTR and RTS are physical lines whose toggling resets most boards; they get their own section with a warning, plus the "don't touch when opening" option that solves the classic surprise of a board rebooting merely because someone opened a viewer.

Arbitrary baud values are first-class — `74880` is typed, not chosen from a list, because ESP8266 boot output needs it and no standard list contains it.

**Baud warning.**

- The warning states its basis (the daemon's `explanation`). It shows "Source" / "See also" links when the basis is a chip fingerprint.
- "Try N" is a measured trial. Possible outcomes: kept / didn't help (switched back) / couldn't be judged (switched back) / unconfirmed (stays, with a switch-back button) / another client changed it (left alone) / couldn't apply (nothing measured).
- A trial makes at most two config changes. After a failed try it offers the next candidate.
- Leaving the page mid-trial asks first.
- The warning re-reads decode health every 10 s while visible. Its staleness gate also uses `newest_sample_t_wall`.

## Approval card

Appears in the GUI when a gated write is requested, and as a desktop notification when the GUI is not focused. Equally actionable from `serialwarden approvals`.

```
┌────────────────────────────────────────────┐
│ 🔒 Write approval          47s until denial│
│ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░             │
│                                            │
│ claude-code (agent · pid 5140)             │
│ read + gated write · 3rd request this      │
│ session                                    │
│                                            │
│ ┌ flash_erase 0x0 0x100000␊              ┐ │
│ │ 66 6C 61 73 68 5F … 30 30 0A (25 bytes)│ │
│ └────────────────────────────────────────┘ │
│                                            │
│ ⚠ danger pattern "erase" — cannot be       │
│   auto-allowed                             │
│                                            │
│ Log context before this request:           │
│ │ I (84s) ota: partition check failed      │
│ │ TX · claude-code: ota_status             │
│ │ E (85s) ota: image invalid, rollback     │
│                                            │
│ [   Deny   ]  [  Allow once  ]             │
│ ☐ Whitelist this pattern (n/a for erase)   │
│                                            │
│ On denial or timeout, claude-code receives │
│ a structured reason — no silent failure.   │
└────────────────────────────────────────────┘
```

Design decisions worth stating:

- **Log context is not optional.** `flash_erase` is alarming alone; preceded by `image invalid, rollback armed` it may be correct. Without context the operator is guessing, and a guessing operator eventually approves reflexively.
- **Bytes appear in both forms.** Readable text for judgement, hex for precision — a trailing `\r` that breaks a command is invisible in the first and obvious in the second.
- **No default focus on "Allow once".** Keyboard-dismissing a dialog must not be able to approve a destructive write.
- **Whitelist checkbox is disabled for danger patterns.** The escape hatch is editing the danger list deliberately, not clicking a checkbox during a decision.
- **The countdown is visible.** The operator knows the request expires and roughly when.

## Clients panel

```
Connected clients (3)
┌────────────────────────────────────────────────────┐
│ 👤 sheldon · GUI · pid 4821          human   RW    │
│    84 B sent · 12 KB received · active             │
│                              [Demote] [Kick]       │
├────────────────────────────────────────────────────┤
│ 🤖 claude-code · MCP · pid 5140      agent  R+GW   │
│    340 KB received                                 │
│    waiting: wait_for "OTA done" — 74s left         │
│                              [Demote] [Kick]       │
├────────────────────────────────────────────────────┤
│ 🔧 esptool · lease · ended 10:32:47  tool  offline │
│    held the port exclusively for 46s (flashing)    │
└────────────────────────────────────────────────────┘
```

Identity is a triple: self-reported name, kernel-verified pid, and type badge. The name is a label a client chose; the pid is a fact from `SO_PEERCRED`. Showing both is what makes the panel trustworthy.

Finished leases remain listed rather than vanishing, so "who touched the board just now" is always answerable.

The agent row shows what it is currently waiting for and how long it has left. Knowing an agent is blocked on `wait_for "OTA done"` — rather than stuck or finished — removes the need to interrupt and ask.

## Audit panel

```
Audit (42 today)                            Export JSONL
┌────────────────────────────────────────────────────┐
│ 10:34:15  you → TX version␊ (8 B)      whitelisted │
│ 10:34:12  claude-code → TX status␊     whitelisted │
│ 10:32:01  esptool → lease 46s (flash)  approved    │
│ 10:29:44  claude-code → TX flash_erase  DENIED     │
│   Reason: no response in 60s; fail-safe denial.    │
│   Structured reason returned to the agent.         │
│   → Jump to the log at offset 8,391,207            │
└────────────────────────────────────────────────────┘
```

Each row is a record in the main stream, which is why "jump to the log at that moment" needs no correlation logic — the sequence number is the record's own. Denied requests keep their full payload; knowing exactly what was attempted is the point.

## Deliberate omissions in v1

- **No tabs for multiple devices.** One device per browser tab. Multi-device layout is a real need for bench work with several boards, and doing it well means solving cross-device time alignment — a v2 feature, not a v1 tab bar.
- **No terminal emulation.** Line-oriented firmware CLIs work well here; a full-screen VT100 application does not, and `serialwarden run -- screen` remains the answer for that case.
- **No themes or layout customisation.** Light and dark follow the system.
