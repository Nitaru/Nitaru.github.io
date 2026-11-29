# A production upgrade deadlocked by the fix for an MTU mismatch

**Status:** R&D patch and step-by-step customer procedure delivered the same day as the escalation. **The outcome after the
customer applied it was not confirmed at the time of writing.**
**Platform:** an OpenStack-based virtualization platform; production cluster, upgrade across two minor versions.

## Summary

During a production upgrade, adding a node failed on an MTU mismatch on the storage network (jumbo frames, 9000). To fix it, the
customer released 4 compute nodes from the cluster. After the MTU was fixed, the nodes could not rejoin: the backend refuses any
compute-cluster change while the compute part of the upgrade is unfinished. And the upgrade could not finish, because the other 14
compute nodes could not enter maintenance without the capacity of the 4 released ones. A deadlock, on production, with the customer
pushing for a live call.

## Impact

- Production upgrade stalled halfway; 4 of 18 compute nodes out of the cluster; reduced capacity and no way to evacuate VMs.
- Urgent priority; customer escalation.

## Timeline (in order)

1. Urgent ticket: adding a node failed with an MTU error.
2. Management backend (celery) logs: the add-node task failed on an MTU mismatch on the storage network between the new node and the rest.
3. The customer released 4 compute nodes to fix the MTU. After the fix, re-adding them failed with
   `Cannot manage compute cluster until compute update is not finished`.
4. Mapped the deadlock: rejoin blocked by the unfinished upgrade; upgrade blocked by too little capacity to evacuate VMs.
5. A first suggestion was to cancel, reset and restart the upgrade. I found a past case where a cancelled upgrade left packages split
   across nodes (some new, some old) and needed an R&D patch to recover, so I argued for escalating before cancelling anything.
6. R&D confirmed that cancelling would not have unlocked the compute part, reproduced the state on a test cluster, and wrote a
   small backend patch: allow compute-only re-adds of nodes that already have the updated packages; everything else stays blocked.
7. I turned R&D's notes into a customer procedure: read-only prechecks; patch on all 5 management nodes with backups; a controlled
   backend restart; re-add the nodes one at a time, with the expected output and a stop condition at every step; and a rollback.

## Root cause

The upgrade's first step installs new deployment tooling on the management nodes, while the compute version recorded in the database
stays old until the whole upgrade finishes; the backend blocks compute changes while the two differ. Releasing nodes in the middle of
an upgrade, to work around the MTU problem, created a state the product had no supported way out of.

## What went well

- Not taking the obvious "cancel and restart" path on production, because a past case showed it could make things worse; R&D
  confirmed it would not have helped.
- Same day from escalation to a tested patch.
- A procedure the customer could follow safely: prechecks first, backups, one node at a time, stop conditions, rollback.

## What went badly

- The network prerequisite (MTU on the storage network) was not checked before the upgrade started.
- Cluster membership was changed mid-upgrade, which is what turned an MTU error into a deadlock.
- The end result was not confirmed back to me at the time of writing, so I cannot claim it worked.

## Action items

| Item | Owner | Status |
|---|---|---|
| Check MTU end-to-end on the storage network before any upgrade | Customer / pre-upgrade checklist | Recommended |
| Do not change cluster membership during an upgrade | Customer / docs | Recommended |
| Backend patch for compute-only re-adds mid-upgrade | R&D | Delivered for this case |
| A supported recovery path in the product for this state | R&D | Requested |

## In short

The pressure was to "just restart the upgrade". I had seen a cancelled upgrade leave a cluster half on one version and half on
another, so I pushed to escalate first, and R&D confirmed that restarting would not have helped. Then my job was to turn a developer's
patch into something a customer could run on production without guessing: what to check first, what output to expect at each step,
when to stop, and how to back out.
