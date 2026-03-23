# Aeneas Reading Order Fix - Reflowable EPUB Only

## Problem Summary

**Issue**: When using Manual Section Boundaries, the sidebar showed correct order but highlighting followed XHTML document order with wrong timing.

**Root Cause**: 
- Audio was generated in correct sidebar/reading order
- Text was extracted and sent to Aeneas in XHTML document order
- Aeneas aligned XHTML-ordered text to sidebar-ordered audio
- Result: Correct order but wrong timing (misaligned)

**Example**:
```
Sidebar Order: 5 → 6 → 7 → 8 → 9 (correct audio order)
XHTML Order:   8 → 9 → 5 → 6 → 7 (document order)

Aeneas received text in order: 8, 9, 5, 6, 7
But audio was in order: 5, 6, 7, 8, 9

Result:
- Item #8 got timing 1:15.95 (should be ~1:22)
- Item #5 got timing 1:22.41 (should be ~1:15)
```

## Solution Implemented

**Fix**: Reorder text segments according to saved reading order BEFORE sending to Aeneas.

**Fallback**: If no saved reading order exists, sort by existing timing data (sidebar order) instead of XHTML order.

This ensures Aeneas aligns text in the correct audio order, producing accurate timing.

## Changes Made

### Reflowable EPUB - Manual Section Boundaries
**File**: `backend/src/routes/audioSyncRoutes.js` (lines ~370-410)

**Before**:
```javascript
const segmentsForPage = filtered.map(...);
const rawResults = await aeneasService.alignPlainSegments(sectionPath, segmentsForPage, ...);
```

**After**:
```javascript
const segmentsForPage = filtered.map(...);

// Load saved reading order from intermediate_data
let reorderedSegments = segmentsForPage;
const readingOrderByPage = intermediateData?.readingOrderByPage;
const savedOrder = readingOrderByPage?.[String(logicalPage)];

if (Array.isArray(savedOrder) && savedOrder.length > 0) {
  // Reorder segments according to saved reading order
  const segmentMap = new Map(segmentsForPage.map(seg => [seg.id, seg]));
  const orderedIds = savedOrder.filter(id => segmentMap.has(id));
  const orderedSegments = orderedIds.map(id => segmentMap.get(id));
  const orderedSet = new Set(orderedIds);
  const remainingSegments = segmentsForPage.filter(seg => !orderedSet.has(seg.id));
  reorderedSegments = [...orderedSegments, ...remainingSegments];
} else {
  // No saved reading order - fall back to sidebar order (timing-based sort)
  const timingMap = new Map();
  existingSyncs.forEach(sync => {
    if (sync.block_id && sync.start_time != null) {
      timingMap.set(sync.block_id, Number(sync.start_time));
    }
  });
  
  const segmentsWithTiming = segmentsForPage.map(seg => ({
    seg,
    timing: timingMap.has(seg.id) ? timingMap.get(seg.id) : Infinity
  }));
  
  segmentsWithTiming.sort((a, b) => {
    if (a.timing === Infinity && b.timing === Infinity) return 0;
    return a.timing - b.timing;
  });
  
  reorderedSegments = segmentsWithTiming.map(item => item.seg);
}

// Send reordered segments to Aeneas
const rawResults = await aeneasService.alignPlainSegments(sectionPath, reorderedSegments, ...);
```

## How It Works

### Data Flow (Before Fix)
```
1. Extract text from XHTML → Order: 8, 9, 5, 6, 7
2. Generate audio → Order: 5, 6, 7, 8, 9 (correct)
3. Send text to Aeneas → Order: 8, 9, 5, 6, 7 (wrong!)
4. Aeneas aligns → Mismatched timing
5. Apply reading order → Correct order, wrong timing ❌
```

### Data Flow (After Fix)
```
1. Extract text from XHTML → Order: 8, 9, 5, 6, 7
2. Load saved reading order → [5, 6, 7, 8, 9]
3. Reorder text before Aeneas → Order: 5, 6, 7, 8, 9 ✅
4. Generate audio → Order: 5, 6, 7, 8, 9 (matches!)
5. Send reordered text to Aeneas → Order: 5, 6, 7, 8, 9 ✅
6. Aeneas aligns → Correct timing ✅
7. Apply reading order → Correct order, correct timing ✅
```

## Testing

### Test Case: Manual Section Boundaries with Custom Order
1. Open Sync Studio for a reflowable EPUB
2. Drag items in sidebar to custom order (e.g., 5→6→7→8→9)
3. Click "Manual Section Boundaries"
4. Play audio and verify:
   - ✅ Sidebar shows correct order
   - ✅ Highlighting follows audio playback order
   - ✅ Timing is accurate (no jumps or misalignment)

### Test Case: No Saved Reading Order (Fallback to Sidebar Order)
1. Open Sync Studio for a job with existing timing data
2. Use manual section boundaries WITHOUT dragging items
3. Verify:
   - ✅ Uses sidebar order (timing-based sort)
   - ✅ Timing is accurate for sidebar order
   - ✅ Console shows: "sorted X/Y segments by existing timing (sidebar order)"

## Key Insight

**The critical fix**: Text must be reordered BEFORE Aeneas alignment, not after.

- ❌ Wrong: Extract text → Aeneas → Apply reading order
- ✅ Correct: Extract text → Apply reading order (or sidebar order) → Aeneas

**Priority for ordering**:
1. Saved reading order (highest priority)
2. Sidebar order (existing timing data)
3. XHTML order (only for new segments without timing)

This ensures Aeneas receives text in the same order as the audio, producing accurate timing.

## Status

✅ **COMPLETE** - Reflowable EPUB manual section boundaries now respect reading order with accurate timing.

## Note

This fix applies to **reflowable EPUBs only**. FXL (fixed-layout) EPUBs are not affected by this change.

