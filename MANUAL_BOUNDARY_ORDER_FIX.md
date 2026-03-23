# Manual Section Boundary Order Fix

## Problem

When using manual section boundaries, segments were being saved in **XHTML document order** instead of **audio playback order**. This caused confusion because:

1. Sidebar showed items in one order (based on timing)
2. Audio played in a different order
3. The order didn't match what the user expected

### Example from Screenshot:

```
Block #2: "Some horses can run more than 50 miles per hour"
- In XHTML: Appears before block #3
- In Audio: Appears AFTER block #3 (later timing)
- In Sidebar: Should appear after block #3
- Problem: Was being synced FIRST because of XHTML order
```

## Root Cause

The `applyReadingOrderToSegments` function was returning segments "as-is" when no saved reading order existed. Since manual section boundaries processes XHTML in document order, segments were being saved in XHTML order rather than audio playback order.

**Code location:** `backend/src/routes/audioSyncRoutes.js` (lines 195-245)

## Solution

Updated `applyReadingOrderToSegments` to **sort by start time** when no saved reading order exists.

### Before:
```javascript
} else {
  // No saved order for this page, keep original order
  reorderedSegments.push(...pageSegments);
  totalPages++;
}
```

### After:
```javascript
} else {
  // No saved order for this page, sort by start time (audio playback order)
  const sortedByTime = pageSegments.sort((a, b) => {
    const startA = Number(a.startTime ?? a.start_time ?? 0);
    const startB = Number(b.startTime ?? b.start_time ?? 0);
    return startA - startB;
  });
  reorderedSegments.push(...sortedByTime);
  totalPages++;
  console.log(`[applyReadingOrder] 📊 No saved order for page ${page}, sorted ${sortedByTime.length} segments by start time`);
}
```

## How It Works Now

### Priority Levels:

1. **Saved Reading Order** (Highest Priority)
   - User manually drags items in sidebar
   - Order is saved to database
   - Segments are saved in this exact order

2. **Audio Playback Order** (Fallback - NEW)
   - Sort by start time in audio
   - Ensures segments match audio playback
   - **This is what the sidebar displays by default**

3. ~~XHTML Document Order~~ (OLD - REMOVED)
   - Was causing the confusion
   - No longer used

## Flow Diagram

### Manual Section Boundaries:

```
1. User sets audio boundaries for sections
   ↓
2. Aeneas aligns text to audio per section
   ↓
3. Results come back in XHTML document order
   ↓
4. applyReadingOrderToSegments() is called
   ↓
5a. If saved order exists → Use it
5b. If no saved order → Sort by start time ← NEW
   ↓
6. Segments saved to database in correct order
   ↓
7. Sidebar displays in audio playback order
   ↓
8. SMIL files use audio playback order
```

## Example Scenario

### XHTML Structure:
```html
<p id="chapter1_page1_p1_s1">Horses are fast, too.</p>
<p id="chapter1_page1_p1_s2">Some horses can run more than 50 miles per hour.</p>
<p id="chapter1_page1_p1_s3">People like to watch horse races and guess which horse will run the fastest.</p>
```

### Audio Timing:
```
chapter1_page1_p1_s1: 1:15.15 - 1:17.08
chapter1_page1_p1_s3: 1:17.09 - 1:22.00  ← Plays BEFORE s2
chapter1_page1_p1_s2: 1:22.00 - 1:26.22  ← Plays AFTER s3
```

### Before Fix:
```
Saved order: s1 → s2 → s3 (XHTML order)
Sidebar shows: s1 → s2 → s3
Audio plays: s1 → s3 → s2
❌ Mismatch!
```

### After Fix:
```
Saved order: s1 → s3 → s2 (Audio timing order)
Sidebar shows: s1 → s3 → s2
Audio plays: s1 → s3 → s2
✅ Perfect match!
```

## Testing

### Test Case 1: Manual Section Boundaries (No Manual Reordering)

1. Upload audio and PDF
2. Set manual section boundaries
3. Click "Run Alignment"
4. Check sidebar order
5. **Expected:** Items appear in audio playback order (by start time)
6. Play audio
7. **Expected:** Audio plays in same order as sidebar

### Test Case 2: Manual Section Boundaries + Manual Reordering

1. Upload audio and PDF
2. Set manual section boundaries
3. Click "Run Alignment"
4. Manually drag items to custom order
5. Verify "Reading order saved" indicator
6. Generate EPUB
7. **Expected:** EPUB uses custom order (saved order takes priority)

### Test Case 3: Verify Console Logs

When running alignment without saved order:
```
[applyReadingOrder] 📊 No saved order for page 1, sorted 15 segments by start time
```

When running alignment with saved order:
```
[applyReadingOrder] ✅ Applied reading order for page 1: 15 ordered, 0 remaining
```

## Benefits

✅ **Consistency:** Segments saved in audio playback order
✅ **Predictability:** Sidebar always shows audio playback order
✅ **No confusion:** Order matches what user hears
✅ **Better UX:** What you hear is what you see
✅ **Flexible:** Still supports manual reordering when needed

## Related Features

This fix works together with:
- **SMIL generation** - Uses same order for EPUB export
- **TTS generation** - Already respects sidebar order
- **Tap-to-sync** - Already respects sidebar order
- **Auto-sync** - Already respects sidebar order

## Files Modified

1. **backend/src/routes/audioSyncRoutes.js**
   - Updated `applyReadingOrderToSegments` function (lines 230-240)
   - Added sort by start time when no saved order exists
   - Added console log for clarity

## Console Logs to Watch

When running manual section boundaries, you'll see:

```
[SyncStudio align] Manual section boundaries complete: 15 sentences, 0 words
[SyncStudio align] 📋 Found saved reading order for 0 pages
[applyReadingOrder] No reading order to apply, returning segments as-is
```

OR (after this fix):

```
[SyncStudio align] Manual section boundaries complete: 15 sentences, 0 words
[SyncStudio align] 📋 Found saved reading order for 0 pages
[applyReadingOrder] 📊 No saved order for page 1, sorted 15 segments by start time
```

The second log confirms segments are being sorted by timing!
