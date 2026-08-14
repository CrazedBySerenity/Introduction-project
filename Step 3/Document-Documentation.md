# Step 3 — Document extraction

Scanned PDFs were the case I kept going back to. It's already limited to text-based PDFs, but a scanned image PDF doesn't show an error — it just prints out almost no text, and I didn't want that pushed to the AI as if that's the final result, since it's the kind of prompt that would print out a made-up answer rather than an honest failure.

So I added a check: if the extracted text comes back under 20 characters, it's treated as a "no readable text layer" and rejected with an error instead of allowing a bad answer through. It's a small fix, but it's the difference between the app telling the user the truth and the app lying.

The detailed setup steps and implementation notes are written up separately in [`Document-Technical-Notes.md`](./Document-Technical-Notes.md) in this same folder — that part was drafted with AI assistance and reviewed by me, so it's kept apart from this write-up.
