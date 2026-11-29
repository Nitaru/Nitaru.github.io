# Live migration failing after an upgrade: a backup bitmap on a read-only volume

**Status:** worked around and escalated; product fix and a safe cleanup procedure requested from R&D.
**Platform:** an OpenStack-based virtualization platform (Nova, QEMU/KVM), customer-operated cluster.

## Summary

After a cluster upgrade, live migration failed for some VMs and worked for others. The customer needed migration to drain nodes
for maintenance. The error shown to the user, `Channel error: Operation not permitted`, said nothing useful. The real cause was a
persistent "dirty bitmap" (used by the backup feature to track changed blocks) on an attached **read-only CD-ROM volume**. The
migration code tells QEMU to ignore bitmaps only on read-write disks, so QEMU tried to modify a read-only bitmap and aborted.

## Impact

- Live migration impossible for the VMs with such a volume attached; maintenance draining of nodes blocked.
- 3 volumes affected; they were members of about 24 backup plans (all disabled).
- No data loss, no VM downtime.

## Timeline (in order)

1. Customer ticket: migration fails for certain VMs, with only `Channel error: Operation not permitted`.
2. Nova compute logs on the source node: the failure, not the cause.
3. The per-VM QEMU log: `Bitmap 'backup_plan:<plan-id>:<id>' is readonly and cannot be modified`.
4. Traced the bitmap to the backup feature, and the failing volume to an attached CD-ROM, not the main disk.
5. Read the migration path: in the `blockdev-reopen` call, the "ignore bitmaps during migration" option was applied only to the
   read-write disk, not to the read-only CD-ROM volume that also carried a bitmap.
6. Found why a CD-ROM had a bitmap at all: the volumes were members of about 24 backup plans, all disabled.
7. Customer confirmed the theory with QEMU `query-block`: 10 VMs **without** such bitmaps migrated fine.
8. Workaround applied, upgrade completed; escalated to R&D with log excerpts and the timeline.

## Root cause

A stale backup bitmap on a read-only volume, combined with a migration code path that skips bitmaps only on read-write disks.

## What went well

- Going past the generic error to the per-VM QEMU log, where the actual message was.
- Testing the theory with a control group (VMs without the bitmap migrate) instead of stopping at a plausible story.
- A workaround that unblocked the upgrade the same day, while the product fix went to R&D.

## What went badly (my mistakes included)

- I first assumed the CD-ROM volumes had been deleted. They existed, status `available`.
- I suspected a single node; all nodes had identical package versions, so that theory was wrong.
- I miscounted the backup plans (26, not 24) and had to correct it in the escalation. Small, but an escalation should be exact.

## Action items

| Item | Owner | Status |
|---|---|---|
| Keep CD-ROM/ISO volumes out of backup plans; do not reattach the 3 affected volumes | Customer | Done |
| Apply the "ignore bitmaps" option to read-only volumes too | R&D | Requested |
| A supported procedure to remove stale bitmaps | R&D | Requested |

## In short

The error the user saw was not the error. The useful message was one layer down, in the QEMU log for that VM, and it named a
bitmap on a volume nobody was looking at. I proved it with the VMs that did not have it, gave the customer a workaround that let
the upgrade finish, and handed R&D the exact code path, not just a symptom. I also corrected my own count before the escalation went out.
