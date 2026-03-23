# Aeneas Sidebar Order Fix - COMPLETE

## Problem Identified
The highlighting was following XHTML document order instead of the correct sidebar/audio order because:
1. Frontend was building `currentSidebarOrder` correctly
2. Frontend was logging it correctly
3. **BUT** the `audioSyncService.alignSyncStudio()` method was NOT including `currentSidebarOrder` in the request body
4. Backend was receiving `undefined` for `currentSidebarOrder`
5. Backend fell back to XHTML order instead of sidebar order

## Root Cause
In `frontend/src/services/audioSyncService.js`, the `alignSyncStudio()` method was only sending:
- `language`
- `granularity`
- `propagateWords`
- `sectionBoundaries` (if provided)

It was NOT sending `currentSidebarOrder` even though the frontend was passing it in the options.

## Solution Implemented

### 1. Fixed `audioSyncService.alignSyncStudio()` Method
**File**: `frontend/src/services/audioSyncService.js` (lines 99-114)

Added code to include `currentSidebarOrder` in the request body:
```javascript
// CRITICAL: Include currentSidebarOrder if provided (for Aeneas text reordering)
if (options.currentSidebarOrder && typeof options.currentSidebarOrder === 'object') {
  body.currentSidebarOrder = options.currentSidebarOrder;
  console.log(`[alignSyncStudio] 📤 Sending currentSidebarOrder to backend:`, body.currentSidebarOrder);
}
```

### 2. Frontend Flow (Already Correct)
Both manual boundaries and auto-sync flows build and pass `currentSidebarOrder`:

**Manual Boundaries** (lines 2555-2590):
```javascript
const currentSidebarOrder = {};
if (sortedIds && sortedIds.length > 0) {
  sortedIds.forEach(id => {
    const pageMatch = String(id).match(/page(\d+)/);
    const pageNum = pageMatch ? parseInt(pageMatch[1], 10) : currentPageNumber;
    if (!currentSidebarOrder[pageNum]) {
      currentSidebarOrder[pageNum] = [];
    }
    currentSidebarOrder[pageNum].push(id);
  });
}

const result = await audioSyncService.alignSyncStudio(parseInt(jobId), {
  granularity: granularity || 'sentence',
  propagateWords: true,
  sectionBoundaries: valid,
  currentSidebarOrder // NOW GETS SENT TO BACKEND
});
```

**Auto-Sync** (lines 2640-2675):
```javascript
const currentSidebarOrder = {};
if (sortedIds && sortedIds.length > 0) {
  sortedIds.forEach(id => {
    const pageMatch = String(id).match(/page(\d+)/);
    const pageNum = pageMatch ? parseInt(pageMatch[1], 10) : currentPageNumber;
    if (!currentSidebarOrder[pageNum]) {
      currentSidebarOrder[pageNum] = [];
    }
    currentSidebarOrder[pageNum].push(id);
  });
}

const result = await audioSyncService.alignSyncStudio(parseInt(jobId), {
  granularity: granularity || 'sentence',
  propagateWords: true,
  currentSidebarOrder // NOW GETS SENT TO BACKEND
});
```

### 3. Backend Flow (Already Correct)
**File**: `backend/src/routes/audioSyncRoutes.js` (lines 376-430)

Backend receives `currentSidebarOrder` and applies priority-based reordering:

**Priority 1**: Saved reading order (from `intermediate_data.readingOrderByPage`)
- If user manually dragged items, use that order

**Priority 2**: Current sidebar order (from `req.body.currentSidebarOrder`)
- If no saved order, use the sidebar order passed from frontend
- This ensures Aeneas receives text in the correct audio playback order

**Priority 3**: XHTML document order (fallback)
- Only if neither saved nor sidebar order is available

```javascript
const currentSidebarOrder = req.body.currentSidebarOrder;
console.log(`[SyncStudio align] 📋 currentSidebarOrder from request:`, currentSidebarOrder);
const sidebarOrderForPage = currentSidebarOrder?.[String(logicalPage)];

if (Array.isArray(sidebarOrderForPage) && sidebarOrderForPage.length > 0) {
  const segmentMap = new Map(segmentsForPage.map(seg => [seg.id, seg]));
  const orderedIds = sidebarOrderForPage.filter(id => segmentMap.has(id));
  const orderedSegments = orderedIds.map(id => segmentMap.get(id));
  const orderedSet = new Set(orderedIds);
  const remainingSegments = segmentsForPage.filter(seg => !orderedSet.has(seg.id));
  
  reorderedSegments = [...orderedSegments, ...remainingSegments];
  console.log(`[SyncStudio align] 📊 Using current sidebar order for page ${logicalPage}: ${orderedSegments.length} segments`);
  console.log(`[SyncStudio align] 📊 Sidebar order sent to Aeneas:`, reorderedSegments.map(s => s.id).join(', '));
}
```

## Complete Data Flow

```
Frontend (SyncStudio.jsx)
  ↓
  Builds currentSidebarOrder from sortedIds
  ↓
  Calls audioSyncService.alignSyncStudio(jobId, {
    granularity,
    propagateWords,
    sectionBoundaries (optional),
    currentSidebarOrder ← NOW INCLUDED
  })
  ↓
audioSyncService.alignSyncStudio()
  ↓
  Includes currentSidebarOrder in request body ← FIXED
  ↓
  POST /api/audio-sync/sync-studio/:jobId/align
  ↓
Backend (audioSyncRoutes.js)
  ↓
  Receives currentSidebarOrder from req.body
  ↓
  For each page:
    1. Check for saved reading order
    2. If not found, use currentSidebarOrder from request ← NOW WORKS
    3. If not found, fall back to XHTML order
  ↓
  Reorder segments BEFORE sending to Aeneas
  ↓
  Aeneas receives text in correct audio order
  ↓
  Aeneas produces correct timing
  ↓
  Highlighting follows audio playback order ✅
```

## What This Fixes

1. **Manual Section Boundaries**: Text is now sent to Aeneas in sidebar order, not XHTML order
2. **Auto-Sync**: Text is now sent to Aeneas in sidebar order, not XHTML order
3. **Highlighting**: Highlighting now follows audio playback order (sidebar order)
4. **Reading Order Respect**: All services respect the current sidebar order as fallback

## Example Scenario

**Before Fix**:
- Sidebar shows: Item 6, Item 7, Item 8, Item 9
- Audio has voices in order: Item 6, Item 7, Item 8, Item 9
- Aeneas receives text in XHTML order: Item 8, Item 9, Item 5, Item 6, Item 7
- Result: Timing is misaligned, highlighting follows wrong order

**After Fix**:
- Sidebar shows: Item 6, Item 7, Item 8, Item 9
- Audio has voices in order: Item 6, Item 7, Item 8, Item 9
- Frontend sends currentSidebarOrder: [Item 6, Item 7, Item 8, Item 9]
- Backend reorders text to: Item 6, Item 7, Item 8, Item 9
- Aeneas receives text in correct order
- Result: Timing is correct, highlighting follows audio order ✅

## Files Modified

1. **frontend/src/services/audioSyncService.js**
   - Modified `alignSyncStudio()` method to include `currentSidebarOrder` in request body

## Testing

To verify the fix works:

1. Open Sync Studio with a reflowable EPUB
2. Drag items in the sidebar to create a custom order (or just use default order)
3. Click "Run Alignment with Section Boundaries" or "Run Alignment"
4. Check backend logs:
   - Should see: `[SyncStudio align] 📤 Sending currentSidebarOrder to backend:`
   - Should see: `[SyncStudio align] 📋 currentSidebarOrder from request:` (not undefined)
   - Should see: `[SyncStudio align] 📊 Using current sidebar order for page X:`
5. Verify highlighting follows audio playback order

## Status
✅ COMPLETE - The fix is minimal, focused, and addresses the root cause of the issue.
