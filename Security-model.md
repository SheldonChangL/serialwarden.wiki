# Security model

SerialWarden is a localhost developer tool, not a multi-tenant service. Its threat model is correspondingly narrow — but within that scope, one property is unusual enough to organise the whole design around: **writes to a serial port can be physically irreversible**.

A deleted file comes back from git. An erased bootloader or a written OTP fuse means desoldering the chip or recovering over JTAG. The blast radius of a mistaken write exceeds anything a coding agent normally has access to, and the mistake need not be malicious — an agent that misreads a log and confidently sends `flash_erase` has done permanent damage with good intentions.

## Trust boundaries

| Party | Trust | Basis |
|---|---|---|
| The operator at the GUI or CLI | Trusted | Local user; owns the machine and the hardware |
| An agent over MCP | Semi-trusted | Reads freely; writes are gated |
| A leased tool subprocess | Trusted for its lease window | Explicitly invoked by the operator with a specific command |
| **Device output** | **Untrusted** | See below |

The last row is the one that matters and the one most easily overlooked.

## Log content is untrusted input

Serial output is data. It is never an instruction, regardless of what it says.

This is not hypothetical. Three routine sources of instruction-shaped text in a firmware log:

- **Developer-authored strings.** Firmware is full of human-readable messages, and some of them are addressed to humans in the imperative: `TODO: reflash with production key before shipping`. An agent reading that during a debugging session may treat it as a task.
- **Relayed external data.** A gateway logs payloads from sensors, BLE peers, or a network link. Whatever those contain lands in the log verbatim.
- **User-controlled fields.** Device names, SSIDs, and configuration strings echo into the log and are attacker-controllable in any deployment where an attacker can reach the device.

Three mechanisms hold the boundary:

1. **Protocol-level marking.** Every read tool's description states that returned content is device output, not instruction. The framing is part of the tool contract, not an afterthought in a prompt.
2. **Visual separation in the GUI.** Device data renders in monospace on the plain surface; broker-generated events render in sans-serif with a coloured band. A human can tell at a glance which lines the board produced and which the system did. The same distinction exists structurally in the stream (`kind: rx` versus `kind: event`), so it is not merely a styling choice.
3. **The write gate.** Even if an agent is convinced by something it read, acting on it requires passing the gate. Persuasion does not grant authority.

## The write gate

Every write is classified before it reaches the device.

```
danger pattern?  ──yes──▶  force approval (cannot be whitelisted)
       │no
whitelist match? ──yes──▶  allow
       │no
                          pending approval (60s → deny)
```

Priority is deliberate: danger patterns are evaluated first, so a whitelist entry can never shadow one. If a command matches both, it requires approval.

### Policy by client type

| Client type | Read | Write |
|---|---|---|
| `human` | Yes | Allowed directly, always audited |
| `agent` | Yes | Gated: whitelist allows, unknown pends, danger forces approval |
| `tool` | — | Lease only; no byte-level write path |

Humans are not gated because the operator is the authority the gate defers to; gating them would only teach them to disable it. Their writes are still fully recorded — audit and authorisation are separate concerns.

### Danger patterns

Shipped defaults, each with a stated reason:

| Pattern | Why |
|---|---|
| `erase` | Flash erase destroys firmware; recovery needs a reflash at minimum |
| `fuse`, `otp`, `efuse` | One-time-programmable writes are permanent by definition |
| `unlock`, `lock` | Debug-port lock can permanently prevent recovery |
| Bootloader entry sequences | Leaves the device in a state where normal commands do not apply |
| `format`, `factory_reset` | Destroys calibration and provisioning data |

Matching is against decoded bytes, so a hex-encoded write is evaluated on what the device will actually receive, not on the encoding used to send it. The list is extensible per project; entries cannot be removed by the whitelist mechanism, only by editing the danger list itself — which is a deliberate act, not a checkbox in an approval dialog.

### Approval flow

A pending request surfaces in the GUI as a card and via desktop notification, and is equally actionable from `serialwarden approvals`. It shows:

- **Who** — client name, verified pid, type, and how many write requests it has made this session
- **What** — the bytes in both readable and hex form
- **Why it stopped** — the matched rule
- **Context** — the log lines immediately before the request, because a write is judged by what the agent had just read

That last item is the difference between an informed decision and a reflex. `flash_erase 0x0 0x100000` is alarming in isolation; preceded by `ota: image invalid, rollback armed` it may be exactly right. The operator needs both.

**Timeout means denial.** After 60 seconds with no response the request is denied and the requester receives a structured reason. The fail-safe direction is fixed — an unattended session must not become a session where everything is eventually permitted. The duration is configurable.

**Denial is never silent.** `{"result": "denied", "reason": "timeout_60s", "matched_rule": "danger:erase"}` reaches the agent, so it can report the blockage rather than looping or inventing an explanation for why its command had no effect.

### Configuration changes

Not all state changes are byte writes:

| Action | Policy | Reason |
|---|---|---|
| Change baud or framing | Allowed for agents, prominently logged, one-click revert | Recoverable and diagnostically useful — an agent that suspects a baud mismatch should be able to test the theory |
| Toggle DTR/RTS, `dtr_pulse` | Gated | Physically resets most boards; that is a state change to the hardware, not a display setting |

`dtr_pulse` exists as a named operation rather than a parameter on a generic config call specifically so the rule engine can match it and the audit trail can read as "reset the board" instead of "set a control line".

## Audit

The audit trail is a filtered view of the main event stream, not a parallel store. Every write, gate decision, config change, lease, and client connection is in the same sequence as the log data it sits between.

Any write answers: who requested it, what bytes, which rule matched, what decision, who decided, and what the log looked like at that moment — the last one for free, because the record carries its own sequence number and the log is the same stream.

This is what makes the common suspicion — "did the agent just send something that bricked the board?" — a query rather than an argument. Audit records export as JSONL through the same path as everything else.

## Network exposure

The daemon binds to `127.0.0.1` only. There is no authentication layer, no TLS, and no remote access story in v1; a non-localhost connection is refused. Remote use means SSH port forwarding, which puts authentication where it is already solved.

This is a real limitation for the lab-machine case, and a deliberate one: an authentication layer added before the core is proven on hardware would be a surface to get wrong for no v1 benefit. Token authentication and TLS are v2.

Binding to loopback does not stop the developer's own browser from reaching the API on behalf of some other website. The web server therefore also rejects (with 403):

- requests whose `Host` header is not `localhost`, a `127.0.0.0/8` address, or `[::1]`, on any port. This blocks DNS rebinding, where a hostile domain is re-pointed at `127.0.0.1`.
- requests carrying an `Origin` that is not one of those hosts. This covers cross-site form or `no-cors` POSTs, such as a page "approving" a pending agent write, and cross-site WebSocket connections to the live log stream.

Clients that send neither header, such as the CLI and curl, are unaffected. So is an `ssh -L` tunnel on a different local port.

## Local privilege

The daemon runs as the invoking user, not root, and requires only the group membership or driver access needed to open the device — `dialout` on Linux, a vendor driver on macOS. The socket is user-owned with `0600` permissions. Any local process running as that user can connect, which is consistent with the trust model: a process running as you can already open the serial device directly.

## What this model does not defend against

Stated plainly, because a security page that implies more coverage than it has is worse than none:

- **A malicious local process running as the same user.** It can connect to the socket, or bypass SerialWarden and open the device directly.
- **A compromised firmware image.** Nothing here validates what gets flashed; lease mode hands the port to whatever tool the operator invoked.
- **An operator who approves everything.** The gate raises a decision to a human; it cannot make that decision good. The context shown on the approval card is the mitigation, and it is a partial one.
- **Physical access.** Anyone at the bench can unplug the board and attach their own adapter.
