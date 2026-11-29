# Postmortems from production support

Cases from my work as an L2 support engineer on an OpenStack-based virtualization platform (KVM/QEMU, Nova, Neutron, distributed
storage), written up in the same format as the [Kubernetes lab's postmortem](https://github.com/Nitaru/Kubernetes-Hands-On/blob/main/docs/postmortems/2026-11-18-redis-outage-takes-down-browsing.md):
what broke, how it was found, the dead ends (mine included), the root cause and what changed.

Read these with two things in mind:
- **Anonymised.** No customer, company, product, host, IP or ticket names.
- **Not re-runnable.** Unlike the labs, there is no repository to re-check them against. The numbers are as recorded in each case at
  the time, and the timelines are ordered steps, not timestamps. Where an outcome was not confirmed back to me, the write-up says so.

| # | Case | What it shows |
|---|---|---|
| 1 | [Live migration failing after an upgrade](01-live-migration-readonly-bitmap.md) | Reading past a vague error to the hypervisor log; proving a theory with a control group |
| 2 | ["Suspicious PowerShell" that was the platform itself](02-powershell-alerts-guest-agent.md) | Security triage from evidence: process tree, decoded payloads, timing pattern |
| 3 | [A production upgrade deadlocked by an MTU fix](03-upgrade-deadlock-mtu.md) | Judgement under pressure: not taking the risky "just restart it" path; turning an R&D patch into a safe runbook |
| 4 | [A security group that could not be deleted](04-orphan-port-security-group.md) | Proving "this is the only cause" when the CLI cannot filter for it |
