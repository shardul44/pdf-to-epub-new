# SMIL Now Matches Sidebar Order (Even Without Manual Reordering)

## What Changed

Previously, when no saved reading order existed, SMIL files would fall back to **XHTML document order**, which could differ from what the user saw in the sidebar.

Now, SMIL files use the **same sort logic as the sidebar**, ensuring consistency between what the user sees and what plays in the EPUB.

## Reading Order Priority

### 1. Saved Reading Order (Highest Priority)
- User manually drags items in sidebar
- Order is auto-saved to database
- SMIL uses this exact order

### 2. Sidebar Default Sort (NEW - Fallback)
- **Same logic as frontend sidebar**
- Sort by status: SYNCED → UNSYNCED → SKIPPED
- Within same status, sort by audio timing (start time)
- **Ensures SMIL matches sidebar display**

### 3. ~~XHTML Document Order~~ (REMOVED)
- Previously used as fallback
- Could differ from sidebar order
- Caused confusion

## Frontend Sidebar Sort Logic

**File:** `frontend/src/pages/SyncStudio.jsx` (lines 260-270)

```javascript
// Default Sort Logic
if (a.data.status === 'SKIPPED' && b.data.status !== 'SKIPPED') return 1;
if (a.data.status !== 'SKIPPED' && b.data.status === 'SKIPPED') return -1;
if (a.data.status === 'UNSYNCED' && b.data.status !== 'UNSYNCED' && b.data.status !== 'SKIPPED') return 1;
if (a.data.status !== 'UNSYNCED' && b.data.status === 'UNSYNCED' && a.data.status !== 'SKIPPED') return -1;
return (a.data.start || 0) - (b.data.start || 0);
```

## Backend SMIL Sort Logic (NEW)

**File:** `backend/src/services/conversionService.js` (lines ~5720-5750)

```javascript
// Fallback: Use same sort logic as frontend sidebar (status-based, then timing)
const getStatus = (sync) => {
  const notes = sync.notes || '';
  if (notes.includes('shouldRead: false') || notes.includes('Read-aloud: disabled')) {
    return 'SKIPPED';
  }
  const hasValidTiming = (sync.start_time ?? sync.startTime ?? -1) >= 0 && 
                         (sync.end_time ?? sync.endTime ?? -1) > (sync.start_time ?? sync.startTime ?? 0);
  return hasValidTiming ? 'SYNCED' : 'UNSYNCED';
};

const statusA = getStatus(a);
const statusB = getStatus(b);

// SKIPPED items go to the end
if (statusA === 'SKIPPED' && statusB !== 'SKIPPED') return 1;
if (statusA !== 'SKIPPED' && statusB === 'SKIPPED') return -1;

// UNSYNCED items go after SYNCED but before SKIPPED
if (statusA === 'UNSYNCED' && statusB !== 'UNSYNCED' && statusB !== 'SKIPPED') return 1;
if (statusA !== 'UNSYNCED' && statusB === 'UNSYNCED' && statusA !== 'SKIPPED') return -1;

// For items with same status, sort by start time (audio playback order)
const startA = Number(a.start_time ?? a.startTime ?? a.clipBegin ?? 0);
const startB = Number(b.start_time ?? b.startTime ?? b.clipBegin ?? 0);
return startA - startB;
```

## Why This Matters

### Before (Problem):
1. User sees items in sidebar sorted by timing: A → B → C
2. User generates EPUB without manually reordering
3. EPUB plays in XHTML document order: C → A → B
4. **Confusion:** "Why doesn't it match what I see?"

### After (Solution):
1. User sees items in sidebar sorted by timing: A → B → C
2. User generates EPUB without manually reordering
3. EPUB plays in sidebar order: A → B → C
4. **Consistency:** "It matches exactly what I see!"

## Example Scenarios

### Scenario 1: Fresh TTS Generation
```
Sidebar shows (sorted by timing):
1. chapter1_s1 (0.0s - 2.5s) - SYNCED
2. chapter1_s2 (2.5s - 5.0s) - SYNCED
3. chapter1_s3 (5.0s - 7.5s) - SYNCED

SMIL will use: chapter1_s1 → chapter1_s2 → chapter1_s3
✅ Matches sidebar order
```

### Scenario 2: With Skipped Items
```
Sidebar shows:
1. chapter1_s1 (0.0s - 2.5s) - SYNCED
2. chapter1_s2 (2.5s - 5.0s) - SYNCED
3. chapter1_s3 (skipped) - SKIPPED

SMIL will use: chapter1_s1 → chapter1_s2 → chapter1_s3
✅ Matches sidebar order (skipped items at end)
```

### Scenario 3: Manual Reordering
```
User drags to reorder:
1. chapter1_s3 (5.0s - 7.5s) - SYNCED
2. chapter1_s1 (0.0s - 2.5s) - SYNCED
3. chapter1_s2 (2.5s - 5.0s) - SYNCED

Saved reading order: ["chapter1_s3", "chapter1_s1", "chapter1_s2"]
SMIL will use: chapter1_s3 → chapter1_s1 → chapter1_s2
✅ Uses saved order (highest priority)
```

## Testing

### Test Case 1: Default Order (No Manual Reordering)
1. Generate TTS or run alignment
2. Check sidebar order
3. Generate EPUB
4. Open EPUB and play audio
5. **Expected:** Audio plays in exact sidebar order

### Test Case 2: With Manual Reordering
1. Drag items to custom order in sidebar
2. Verify "Reading order saved" indicator
3. Generate EPUB
4. Open EPUB and play audio
5. **Expected:** Audio plays in custom order

### Test Case 3: With Skipped Items
1. Mark some items as "Skip" in sidebar
2. Check they appear at bottom of sidebar
3. Generate EPUB
4. Open EPUB and play audio
5. **Expected:** Skipped items play last (or not at all)

## Console Logs

When generating SMIL, you'll see:

```
[SMIL Page 1] Using saved reading order with 15 elements
```
OR
```
[SMIL Page 1] No saved or XHTML reading order - will use sidebar sort logic (status + timing)
```

This tells you which priority level is being used.

## Benefits

✅ **Consistency:** SMIL always matches sidebar display
✅ **Predictability:** Users know exactly what order will play
✅ **No confusion:** No more "why is EPUB order different?"
✅ **Better UX:** What you see is what you get
✅ **Flexible:** Still supports manual reordering when needed

## Files Modified

1. **backend/src/services/conversionService.js**
   - Updated `generateSMILContent` sort logic (lines ~5720-5750)
   - Replaced hierarchy-based sort with status-based sort
   - Added status detection from sync notes
   - Added console logs for clarity

2. **SMIL_READING_ORDER_FIX.md**
   - Updated documentation to reflect new behavior
   - Added reading order priority explanation
   - Updated benefits section
