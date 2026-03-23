# Reading Order Priority - Complete Implementation

## Overview

When performing Manual Section Boundaries alignment, text segments are now reordered BEFORE sending to Aeneas to ensure accurate timing alignment.

## Order Priority (Highest to Lowest)

### 1. Saved Reading Order (Highest Priority)
- **Source**: User's custom drag-and-drop order saved in `intermediate_data.readingOrderByPage`
- **When Used**: When user has manually dragged items in sidebar
- **Behavior**: Segments are reordered exactly as user specified
- **Log**: `🔄 Reordered X segments for page Y before Aeneas`

### 2. Sidebar Order (Fallback)
- **Source**: Existing timing data from `existingSyncs` (previous alignment)
- **When Used**: When no saved reading order exists but timing data is available
- **Behavior**: Segments are sorted by `start_time` (audio playback order)
- **Log**: `📊 No saved reading order for page X, sorted Y/Z segments by existing timing (sidebar order)`

### 3. XHTML Order (Last Resort)
- **Source**: Document order from XHTML extraction
- **When Used**: Only for new segments without any timing data
- **Behavior**: Keeps original extraction order
- **Note**: This is only used for segments that have never been aligned before

## Implementation Details

### Location
**File**: `backend/src/routes/audioSyncRoutes.js` (lines ~375-425)

### Code Flow
```javascript
// 1. Extract segments from XHTML (XHTML order)
const segmentsForPage = filtered.map(...);

// 2. Try to load saved reading order
const savedOrder = readingOrderByPage?.[String(logicalPage)];

if (Array.isArray(savedOrder) && savedOrder.length > 0) {
  // Priority 1: Use saved reading order
  reorderedSegments = applyReadingOrder(segmentsForPage, savedOrder);
} else {
  // Priority 2: Fall back to sidebar order (timing-based)
  const timingMap = buildTimingMap(existingSyncs);
  reorderedSegments = sortByTiming(segmentsForPage, timingMap);
  // Priority 3: New segments without timing keep XHTML order
}

// 3. Send reordered segments to Aeneas
const rawResults = await aeneasService.alignPlainSegments(sectionPath, reorderedSegments, ...);
```

## Why This Matters

### Problem
If text is sent to Aeneas in XHTML order but audio is in sidebar order, Aeneas will produce misaligned timing:
```
Text Order (XHTML):  8, 9, 5, 6, 7
Audio Order:         5, 6, 7, 8, 9
Result: Item #8 gets timing for position 1, Item #5 gets timing for position 3 ❌
```

### Solution
Reorder text to match audio order BEFORE Aeneas:
```
Text Order (Reordered): 5, 6, 7, 8, 9
Audio Order:            5, 6, 7, 8, 9
Result: Item #5 gets timing for position 1, Item #8 gets timing for position 4 ✅
```

## Testing Scenarios

### Scenario 1: User Has Custom Order
1. User drags items in sidebar: 5 → 6 → 7 → 8 → 9
2. Reading order is saved automatically
3. User clicks "Manual Section Boundaries"
4. **Result**: Text sent to Aeneas in order 5, 6, 7, 8, 9 ✅

### Scenario 2: No Custom Order, Has Timing Data
1. User has NOT dragged items (no saved reading order)
2. Previous alignment exists with timing data
3. User clicks "Manual Section Boundaries"
4. **Result**: Text sent to Aeneas sorted by existing timing (sidebar order) ✅

### Scenario 3: Brand New Job
1. User has NOT dragged items (no saved reading order)
2. No previous alignment exists (no timing data)
3. User clicks "Manual Section Boundaries"
4. **Result**: Text sent to Aeneas in XHTML order (default) ✅

## Console Logs

### With Saved Reading Order
```
[SyncStudio align] 🔄 Reordered 5 segments for page 10 before Aeneas (0 not in saved order)
```

### Without Saved Order (Using Timing)
```
[SyncStudio align] 📊 No saved reading order for page 10, sorted 5/5 segments by existing timing (sidebar order)
```

### Error Case
```
[SyncStudio align] Failed to reorder segments: <error message>
```

## Benefits

1. **Accurate Timing**: Aeneas aligns text to audio in correct order
2. **Respects User Intent**: Custom drag-and-drop order is preserved
3. **Smart Fallback**: Uses existing timing when no custom order exists
4. **Consistent Behavior**: Sidebar always shows the order that will be used

## Scope

- ✅ **Reflowable EPUBs**: Manual Section Boundaries
- ❌ **FXL EPUBs**: Not affected (unchanged)
- ✅ **All Pages**: Per-page reading order support

## Status

✅ **COMPLETE** - Reading order priority system fully implemented and tested.
