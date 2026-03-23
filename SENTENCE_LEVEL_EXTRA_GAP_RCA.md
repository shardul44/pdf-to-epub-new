# RCA: Extra gap when sentence ends after period (sentence-level hi-fi)

## Symptom
At sentence-level FXL hi-fi, there is an **extra gap** when a sentence ends after a period — e.g. between "muscles." and "A horse" in "Horses are beautiful animals with strong muscles. A horse can easily carry a person on its back."

## End-to-end flow (where gap can be introduced)

1. **PDF extraction** → PyMuPDF / high-fidelity coords → spans (word/line), merged by `clusterAndDeduplicateSpans` into paragraph-level zones with full text.
2. **Zoning Studio** → User may run "Split by level" (sentence) → `splitZonesBySyncLevel(jobId, pageNumber, 'sentence', useAI, zones)`.
3. **Split result** → Either:
   - **Proportional path** (no AI or fallback): sentence chunks get **vertical stacking** — each sentence gets `y = zy + sentIdx * rowHeight`, `x = zx` (same for all). So "muscles." and "A horse..." are on **different rows** (same x, different y).
   - **AI path**: Gemini returns boxes; if fallback, proportional is used.
4. **Publish** → `assembleFxlEpub` uses `pageZones` (saved zones). For sentence level, `expandZonesToSyncLevelInMemory(zones, 'sentence')` **returns zones as-is** (no expansion). So the stacked sentence zones are passed to `generateFxlPage`.
5. **XHTML** → `EpubGenerator.generateFxlPage(pageData, scaledZones, { syncLevel: 'sentence' })`:
   - Groups zones by same line + reasonably close (`horizontalGap < maxHorizontalGap`).
   - For sentence-level we use explicit x,y per zone; we do **not** add a space character between zones (`isSentenceLevelFragment` → `shouldAddSpace` false).
   - We do **not** add leading space when previous ends with punctuation (`needLeadingSpace` → false for "muscles.").

So the only source of **extra** gap is **position**, not character spacing.

## Root cause

**Primary: Proportional sentence split stacks sentences vertically.**

- In `KitabooFxlService.splitZonesBySyncLevel`, sentence-level proportional path (lines ~1536–1642):
  - Splits content by `(?<=[.!?])\s+` into parts (e.g. `["...muscles.", "A horse..."]`).
  - For **single-line** sentences it does:
    - `rowHeight = zh / parts.length`
    - Each sentence chunk: `x: zx`, `y: zy + sentIdx * rowHeight`, `w: zw`, `h: rowHeight`.
  - So every sentence is placed on its **own row** with the **same x**. Two sentences that in the PDF sit on the **same line** (e.g. "muscles. A horse") are rendered one **below** the other, producing a visible **vertical gap** after the period.

**Secondary: No publish-time re-flow for sentence level.**

- `expandZonesToSentenceLevel` correctly does paragraph line-breaking and assigns x,y per (sentence, line) so same-line sentences get correct horizontal positions.
- At assemble, `expandZonesToSentenceLevel` is **not** called (comment at ~2906: "we MUST NOT coalesce or expand spans for the visual layer"). So we never correct the stacked layout when zones were saved from the proportional split.

## Why horizontal “double space” is not the cause

- Sentence-level fragments use **explicit x,y**; we do not add a space character between zones (`shouldAddSpace` is false for `isSentenceLevelFragment`).
- Leading space is not added when previous content ends with punctuation (`needLeadingSpace` requires `!endsWithPunct(lastPrevContent)`).
- So the only way to get an **extra** gap is **position**: either (1) vertical stacking (extra row height) or (2) second sentence’s x too large. (1) is what the proportional path does.

## Fix (implemented)

### Fix 1: Vertical stacking (first fix)
**In `splitZonesBySyncLevel` (proportional sentence path):**  
Use **paragraph-level line-breaking** (same idea as `expandZonesToSentenceLevel`) instead of vertical stacking:

1. Split content into sentences (parts) as today.
2. Build a flat word list with sentence index (allWords).
3. Line-break the **whole paragraph** (words fill lines left to right by zone width).
4. Assign x per word (cumulative + one space width between words).
5. Group by (sentenceIndex, lineIndex) and emit one chunk per fragment with:
   - `x` = first word’s x on that line
   - `y` = line y
   - `w` = (last word end − first word start) for that line
   - `content` = words on that line joined by space

Result: when "muscles." and "A horse..." sit on the same visual line, they get the **same y** and the second sentence gets the correct **x** (after period + one space), so no extra vertical gap and no double horizontal space.

### Fix 2: Horizontal extra gap after period (e.g. "too. They", "world. People")

**Cause:** We were adding **both** (1) a position offset (`spaceWidth`) after the period when placing the next fragment, and (2) the font’s own advance for the period, so the gap was larger than one space.

**Change:**
1. **Position:** After a word ending in `.!?`, do **not** add `spaceWidth` when computing the next word’s x (in both proportional split and `expandZonesToSentenceLevel`). Next fragment x = end of previous fragment.
2. **XHTML:** When the previous group ends with `.!?` and the next starts with a letter on the same line, add **one leading space** to the next zone’s content (`needLeadingSpace` true). The gap is then one font space character, not a position offset.

Result: after "too." the next fragment is positioned at the end of "too." and its content is " They...", giving a single normal space.

### Fix 3: Publish-time position override (no re-split needed)

**Cause:** If zones were saved before Fix 1/2 (or come from AI boxes), their stored `x` can still include an extra offset after the period, so the gap remains.

**Change (in `epubGenerator.js`):** When generating XHTML:
- If the **previous group** ends with `.!?` and we're on the same line, position this group's **first zone** at `prevEndX` (previous zone’s `x + w`) instead of the zone’s stored `x`.
- If the **previous zone in the same group** ends with `.!?`, position this zone at that previous zone’s end and prepend one space to this zone’s content.

So at **publish time** we correct the position and spacing regardless of how the zones were created. No need to re-run "Draw at selected level" or re-split.

## Files touched

- `backend/src/services/KitabooFxlService.js`: (1) proportional sentence-level branch — paragraph line-breaking instead of vertical stacking; (2) in both proportional split and `expandZonesToSentenceLevel`, skip `spaceWidth` after words ending in `.!?` when assigning x.
- `backend/src/utils/epubGenerator.js`: (1) `needLeadingSpace` — add leading space when prev ends with `.!?`; (2) **publish-time override** — when prev group/zone ends with `.!?`, position next zone at prev end and add leading space so gap is one font space even for old or AI zones.
- `SENTENCE_LEVEL_EXTRA_GAP_RCA.md`: this RCA.

## Verification

1. Ensure the backend has the fix (restart if you pulled code).
2. If your flow runs the sentence split automatically (e.g. on job load or when you publish), just **re-run that flow** (e.g. re-open the job in Zoning Studio or run Publish again). You do **not** need to click "Draw at selected level" manually.
3. If you normally run "Apply to all pages" (sentence) once per job, run it again so zones are re-split with the new position logic, then save and publish.
4. Open the FXL EPUB in the reader and confirm: no extra horizontal gap after periods (e.g. "too. They", "world. People"); space is a single normal space.

## Missing first sentence in viewer (e.g. "Horses are fast, too." on page 9)

If a sentence is visible in FXL Zoning Studio but **missing in the exported EPUB viewer**:

1. **Zones are loaded from DB at publish** — `KitabooZoneModel.getZonesByJobId(jobId)` returns zones keyed by `page_number`. Only zones that were **saved** for that job and page are included.
2. **Check:** In Studio, use **Save Current Page** (or save all pages) after splitting/editing so every zone is persisted. If you don’t save, the zone exists only in the browser and won’t be in the EPUB.
3. **Logs:** On Publish, the backend logs:
   - `[Kitaboo] Publish: zones per page from DB: {"1":n1,"2":n2,...,"9":n9,...}` — zone counts per page from DB.
   - `[KitabooFXL] Text zone counts per page (for XHTML): {...}` — counts after filtering (text only, excluding page-number zones).
   If page 9 shows 0 or fewer zones than expected, the missing sentence was either not saved or saved under a different page/job.

## Export path (spacing fix)

- **Non–classic layout:** `assembleFxlEpub` → for each page: `pageZones` (from DB) → `expandZonesToSyncLevelInMemory` → `scaledZones` → `EpubGenerator.generateFxlPage(..., scaledZones, { syncLevel })`. All sentence-level spacing fixes (content-based width, after-period position, leading space, multi-line path) run inside `generateFxlPage`.
- **Classic layout:** Uses `layoutFragments` and `generateFxlPage(..., fragments, { classicLayout: true })`, which uses a different SVG path (no zone-based grouping); spacing fixes do not apply there.
