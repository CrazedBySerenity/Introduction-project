# Step 5 — Organisations and permissions

The last-admin check was where I found a real bug, not just a hypothetical one. The original version fetched the target member's role once, before opening a transaction, and used that value inside the check for whether removing or demoting them would leave the organisation with zero admins. That's fine on its own — but if two admin actions land close together, each one can be working off a snapshot that's already gone stale by the time it actually runs, so both can pass the "is this safe?" check and both succeed, even though only one of them should have been allowed.

I found this by deliberately writing a test that races two of these calls against each other, and it did reproduce a real double-success — an org left with no admins at all, which locks it out of its own admin actions permanently.

The fix was to move both the check and the lock inside the same transaction: lock every membership row for the org, in a stable order so the two functions can't deadlock each other, and read the current role and admin count from that locked, fresh state instead of the value fetched before the transaction opened. The regression test that found the bug now stays in place to guard against it coming back.

The detailed setup steps and implementation notes are written up separately in [`Organisations-Technical-Notes.md`](./Organisations-Technical-Notes.md) in this same folder — that part was drafted with AI assistance and reviewed by me, so it's kept apart from this write-up.
