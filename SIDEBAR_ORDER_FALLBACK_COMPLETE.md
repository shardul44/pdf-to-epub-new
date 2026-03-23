# Sidebar Order Fallback - Reflowable EPUB Only

## Problem

When no saved reading order exists, alignment services were using XHTML document order instead of the current sidebar order, causing incorrect timing.

**Example**:
- Sidebar shows: Item 6, Item 7, Item 8 (correct order)
- XHTML order: Item 8, Item 6, Item 7 (document order)
- Aeneas received text in XHTML order → wrong timing

## Solution

Reflowable EPUB alignment services now use a 3-level priority for ordering:

1. **Saved Reading Order** (highest priority) - User's custom drag-and-drop order
2. **Current Sidebar Order** (NEW fallback) - The order shown in the UI right now
3. **XHTML Order** (last resort) - Only if neither of the above exists

## Changes Made

### Frontend Changes

**File**: `frontend/src/pages/SyncStudio.jsx`

#### 1. Manual Section Boundaries (lines ~2555-2580)
```javascript
// Collect current sidebar order
const currentSidebarOrder = {};
if (sortedIds && sortedIds.length > 0) {
  sortedIds.forEach(id => {
    const pageMatch = String(id).match(/page(\d+)/);
    const pageNum = pageMatch ? parseInt(pageMatch[1], 10) : currentPage;
    if (!currentSidebarOrder[pageNum]) {
      currentSidebarOrder[pageNum] = [];
    }
    currentSidebarOrder[pageNum].push(id);
  });
}

// Pass to backend
const result = await audioSyncService.alignSyncStudio(parseInt(jobId), {
  granularity: granularity || 'sentence',
  propagateWords: true,
  sectionBoundaries: valid,
  currentSidebarOrder // NEW!
});
```

#### 2. Auto-Sync (lines ~2640-2670)
```javascript
// Collect current sidebar order
const currentSidebarOrder = {};
if (sortedIds && sortedIds.length > 0) {
  sortedIds.forEach(id => {
    const pageMatch = String(id).match(/page(\d+)/);
    const pageNum = pageMatch ? parseInt(pageMatch[1], 10) : currentPage;
    if (!currentSidebarOrder[pageNum]) {
      currentSidebarOrder[pageNum] = [];
    }
    currentSidebarOrder[pageNum].push(id);
  });
}

// Pass to backend
const result = await audioSyncService.alignSyncStudio(parseInt(jobId), {
  granularity: granularity || 'sentence',
  propagateWords: true,
  currentSidebarOrder // NEW!
});
```

### Backend Changes

**File**: `backend/src/routes/audioSyncRoutes.js`

#### Manual Section Boundaries - Reflowable (lines ~376-430)
```javascript
// Priority 1: Use saved reading order
if (Array.isArray(savedOrder) && savedOrder.length > 0) {
  // Reorder according to saved reading order
  reorderedSegments = applyOrder(segmentsForPage, savedOrder);
  console.log(`✅ Reordered using saved order`);
}
// Priority 2: Use current sidebar order (NEW!)
else {
  const currentSidebarOrder = req.body.currentSidebarOrder;
  const sidebarOrderForPage = currentSidebarOrder?.[String(logicalPage)];
  
  if (Array.isArray(sidebarOrderForPage) && sidebarOrderForPage.length > 0) {
    reorderedSegments = applyOrder(segmentsForPage, sidebarOrderForPage);
    console.log(`📊 Using current sidebar order`);
  }
  // Priority 3: Fall back to XHTML order
  else {
    console.log(`⚠️ Using XHTML extraction order`);
  }
}
```

## Services Affected

### ✅ Now Using Sidebar Order Fallback
1. **Manual Section Boundaries** (Reflowable EPUB)
2. **Auto-Sync** (Reflowable EPUB)

### ✅ Already Working Correctly
1. **TTS Generation** - Already uses `sortedIds` directly
2. **Tap-to-Sync** - Saves directly from UI, no reordering needed

### ❌ Not Affected
1. **FXL-Style Alignment** - Unchanged (as requested)

## How It Works

### Data Flow

```
Frontend (SyncStudio.jsx):
1. User sees items in sidebar: 6, 7, 8, 9 (sortedIds)
2. User clicks "Manual Section Boundaries" or "Auto-Sync"
3. Frontend collects sortedIds and groups by page
4. Frontend sends currentSidebarOrder to backend

Backend (audioSyncRoutes.js):
1. Extract text from XHTML (XHTML order: 8, 6, 7, 9)
2. Check for saved reading order (Priority 1)
3. If not found, check for currentSidebarOrder (Priority 2) ← NEW!
4. Reorder text to match sidebar order: 6, 7, 8, 9
5. Send reordered text to Aeneas
6. Aeneas aligns text in correct order
7. Return accurate timing
```

### Order Priority

```
┌─────────────────────────────────────┐
│  1. Saved Reading Order             │ ← User manually dragged items
│     (intermediate_data)             │
├─────────────────────────────────────┤
│  2. Current Sidebar Order (NEW!)    │ ← Current UI order (sortedIds)
│     (req.body.currentSidebarOrder)  │
├─────────────────────────────────────┤
│  3. XHTML Document Order            │ ← Last resort fallback
│     (extraction order)              │
└─────────────────────────────────────┘
```

## Testing

### Test Case 1: No Saved Order, Sidebar Shows Correct Order
1. Open Sync Studio
2. Sidebar shows items: 6, 7, 8, 9 (correct audio order)
3. Click "Manual Section Boundaries" or "Auto-Sync"
4. **Expected**: Text sent to Aeneas in order 6, 7, 8, 9
5. **Result**: Timing is accurate ✅

**Console Logs**:
```
[Manual Boundaries] 📋 Passing current sidebar order for X pages
[SyncStudio align] 📊 Using current sidebar order for page 11: 4 segments
[SyncStudio align] 📊 Sidebar order sent to Aeneas: item6, item7, item8, item9
```

### Test Case 2: With Saved Order
1. Drag items in sidebar to custom order
2. Wait for "Reading order saved" message
3. Click "Manual Section Boundaries"
4. **Expected**: Uses saved order (Priority 1)
5. **Result**: Timing is accurate ✅

**Console Logs**:
```
[SyncStudio align] ✅ Reordered X segments for page Y before Aeneas
[SyncStudio align] ✅ Final order sent to Aeneas: ...
```

### Test Case 3: Brand New Job
1. Open Sync Studio for new job
2. No saved order, no previous alignment
3. Click "Auto-Sync"
4. **Expected**: Uses sidebar order (Priority 2)
5. **Result**: Timing is accurate ✅

## Benefits

1. **No Manual Dragging Required**: Sidebar order is used automatically
2. **Consistent Behavior**: All reflowable services use the same order priority
3. **Accurate Timing**: Aeneas receives text in correct audio order
4. **User-Friendly**: Works out of the box without extra steps

## Status

✅ **COMPLETE** - Reflowable EPUB alignment services now use sidebar order as fallback when no saved reading order exists.

## Scope

- ✅ **Reflowable EPUBs**: Manual Section Boundaries, Auto-Sync
- ❌ **FXL EPUBs**: Not affected (unchanged)

## Notes

- TTS generation already uses `sortedIds` directly (no changes needed)
- Tap-to-sync saves directly from UI (no reordering needed)
- The sidebar order is computed from saved reading order + status + timing
- This ensures the fallback order matches what the user sees in the UI
- FXL-style alignment remains unchanged as requested

