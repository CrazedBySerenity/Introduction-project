# Step 6 — Design pass

The alternatives I wanted going with was a dense table or a kanban-style board for statuses. The table won on the raw scan density, but it would seem cold and beat the calm feel the rest of the product is going for. The kanban board seemed to fit into a status-first metaphor, but that's more of structure than what the current scope needs, as the backend didn't change, so the board would have added complexity without any functionality behind it.

What I went with instead was a refined version of the existing list: same teal identity, but with clear hierarchy, consistent type, and explicit states for empty/loading/error/in-flight/success instead of it all looking the same. It's the option that actually served the three surfaces I was asked to improve, without inventing new things.

The full problems audit, alternatives table, and before/after screenshots are written up separately in [`Design-Technical-Notes.md`](./Design-Technical-Notes.md) in this same folder — that part was drafted with AI assistance and reviewed by me, so it's kept apart from this write-up.
