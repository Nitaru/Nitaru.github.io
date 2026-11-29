# "Suspicious PowerShell" in customer VMs that was the platform itself

**Status:** explained; customer given two mitigations; a product-level on/off setting requested from R&D.
**Platform:** an OpenStack-based virtualization platform with a QEMU guest agent in Windows VMs.

## Summary

A customer's endpoint antivirus kept raising incidents on Windows VMs: PowerShell started with `-EncodedCommand` (base64-encoded
scripts), a classic malware pattern. The customer asked whether their VMs were compromised. They were not. The commands came from
the host side, through the QEMU guest agent, run by a built-in inventory feature of the platform's node agent that is on by default.

## Impact

- Repeated security incidents for the customer's security team, and real doubt about whether the VMs were compromised.
- No actual compromise found, no data changed: the scripts were read-only.

## Timeline (in order)

1. Customer ticket: are our VMs compromised?
2. Windows Event Log: the parent process of PowerShell was `qemu-ga` (the QEMU guest agent), with `guest-exec called` events, so the
   commands were sent from the host, not started inside the guest.
3. Decoded the base64 payloads (UTF-16LE): three read-only inventory scripts (services via `Win32_Service`, processes via
   `Get-Process` with performance counters, one registry key).
4. Timing: hourly, at a fixed minute per VM, which points to a scheduler, not an attacker.
5. Customer confirmed no third-party tooling on the nodes.
6. Escalated to R&D with the decoded scripts and the timing; R&D confirmed the source.

## Root cause

A built-in workload-inventory feature of the platform's node agent, enabled by default: once an hour, on every node, it runs
inventory commands inside each VM through the guest agent and keeps the results locally for 7 days. Legitimate, but it looks
exactly like a living-off-the-land attack to an endpoint security product, and the customer had no way to know about it.

## What went well

- Treating "is it malware?" as a question for evidence: parent process, decoded payload, timing, and what is installed on the host.
- Decoding the payloads before answering, so the answer was "these three scripts, here is what each reads", not "probably fine".

## What went badly

- The customer's security team had to discover the behaviour themselves. A default that executes code inside customer VMs
  should be documented and switchable.

## Action items

| Item | Owner | Status |
|---|---|---|
| Narrow antivirus exclusion: PowerShell whose parent is the signed `qemu-ga.exe` only | Customer | Offered |
| Per-node config override that disables the job (survives reboots and updates; must be repeated on new nodes) | R&D / customer | Provided |
| A product-level on/off setting, and documentation of the feature | R&D | Requested |

## In short

A security alert is a claim, and I check claims with evidence. The process tree showed the guest agent, which means the host. The
decoded scripts were read-only inventory. The hourly fixed-minute pattern looked like a scheduler. Together that pointed to the
platform, R&D confirmed it, and the customer got a narrow exclusion instead of a broad one, plus a way to switch it off.
