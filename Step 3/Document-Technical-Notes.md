> **AI-drafted technical reference.** This file covers the mechanics of Step 3's document upload and AI extraction (upload validation, extraction pipeline, cost, display, and states). Reviewed and verified against the actual code and tests. See [`Document-Documentation.md`](./Document-Documentation.md) in this folder for the human write-up. Background-job mechanics (queueing, retries, the claim race-condition fix) are covered separately in `../Step 4/Background-Jobs-Technical-Notes.md` — this file focuses on upload and extraction, not the job runner.

## Upload validation

`app/dashboard/documents/actions.ts` (`uploadDocument`), in order:
1. Rejects empty/missing file.
2. Rejects anything over `MAX_PDF_SIZE_BYTES` (10 MB).
3. Checks the file's actual bytes start with the PDF magic number (`%PDF-`) — not just the filename extension or browser-reported MIME type, since either can claim anything regardless of real content.
4. Stores the raw bytes in `document.fileData` with status `PENDING`, then queues the background extraction job (see Step 4 notes). If queueing itself fails, the document is immediately marked `FAILED` with the file data cleared, rather than left stuck on `PENDING` forever with no job behind it.

## Text extraction and the "scanned PDF" case

`lib/pdf.ts` uses `unpdf` to pull the text layer out of the PDF. If the extracted text is under 20 characters after trimming, it's treated as having no usable text layer (e.g. a scanned/image-only PDF) and rejected with `UnsupportedPdfError` rather than sending near-empty text to the AI and getting a low-quality or hallucinated result back. **This is the current scope limit**: only text-based PDFs are supported; scanned/photographed documents need OCR, which isn't implemented.

## AI extraction

`lib/ai-extraction.ts`:
- Model: `gpt-5-mini`, called via OpenAI's structured-output mode (`chat.completions.parse` + a Zod response schema), so the response is guaranteed to match the expected shape or the call fails cleanly.
- Input is capped at the first 15,000 characters of extracted text, regardless of document length. This bounds cost per document (~$0.002, or roughly $2 per 1,000 documents processed — see `.env.example`) and keeps latency predictable, at the cost of not reading past that point in a very long document.
- The result schema (`lib/document-validation.ts`): `title` (≤200 chars), `summary` (≤2000 chars), `importantDates` (≤20 items), `obligations` (≤20 items), `riskLevel` (`LOW`/`MEDIUM`/`HIGH`).
- Belt-and-suspenders validation: even though the SDK already enforces the schema at the API layer, the parsed result is re-validated with `extractionResultSchema.safeParse` before anything is trusted — so a future SDK or model change can't silently start saving data that doesn't actually match the shape the rest of the app assumes.

## Display

`DocumentRow` renders differently per status:
- `PENDING` / `PROCESSING`: an in-flight banner ("Queued for extraction" / "Extracting structured details") with an animated progress indicator.
- `FAILED`: the stored `errorMessage` shown inline as an alert.
- `COMPLETED`: summary, important dates, and obligations rendered as their own sections; risk level shown as a colored status chip (neutral/amber/rose for low/medium/high).

## Auto-refresh

`DocumentsAutoRefresh` polls `router.refresh()` every 2.5s, but only while at least one document on the page is `PENDING` or `PROCESSING` — it's inert once nothing is in flight, so it isn't calling the server indefinitely.

## Tests

- `pdf.test.ts` — text extraction, including the too-short/scanned-PDF rejection path.
- `ai-extraction.test.ts` — successful structured extraction, and failure paths (missing API key, malformed/unparseable AI response).
- `document-validation.test.ts` — schema boundaries (max lengths, array limits, enum values).
- `document-json.test.ts` — safe parsing of the `Json` columns (`importantDates`/`obligations`) back into string arrays.

## Where to look in the app

- `/dashboard/documents` — upload, list, results
- `app/dashboard/documents/actions.ts` — `uploadDocument`, `deleteDocument`
- `lib/pdf.ts` — text extraction
- `lib/ai-extraction.ts` — the OpenAI call
- `lib/document-validation.ts` — upload limits + extraction result schema
