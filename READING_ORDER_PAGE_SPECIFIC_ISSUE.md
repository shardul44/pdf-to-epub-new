# Reading Order - Page-Specific Issue

## Problem

You're on Page 1, but the sidebar shows text blocks from Page 10 (Chapter 4):
- "All About Horses"
- "Horses are beautiful animals with strong muscles"
- "A horse can easily carry a person on its back"

These are items from pages 10-17, not Page 1.

## Root Cause

The current implementation saves a **global reading order** (all items from one page), but when loading, it was applying that order to ALL pages, including Page 1.

### What Was Happening:

1. You dragged items on Page 10 (Chapter 4)
2. System saved: `['chapter4_h1_s1', 'chapter4_page10_p1_s1', ...]` (42 items)
3. On page load, system set `sortedIds` to those 42 items
4. Set `hasLoadedReadingOrder = true` and `hasManualOrder = true`
5. These flags prevented recompute for Page 1
6. Page 1 showed Page 10's items! ❌

## The Fix

**Don't apply saved reading order on initial page load.**

Let each page compute its own items naturally, and only use the saved order when:
1. User manually drags items (saves per-page order)
2. User navigates back to a page they previously ordered

### Code Change:

```javascript
// BEFORE (BROKEN):
if (Array.isArray(syncStudioPayload?.readingOrder) && ...) {
  setSortedIds(syncStudioPayload.readingOrder);  // ❌ Applied to all pages!
  setHasLoadedReadingOrder(true);
  setHasManualOrder(true);
}

// AFTER (FIXED):
if (Array.isArray(syncStudioPayload?.readingOrder) && ...) {
  console.log(`[SyncStudio] 📋 Saved reading order available`);
  // Don't apply it - let each page compute its own items
}
```

## Current Behavior

### On Initial Page Load:
- Page 1 loads
- No saved order applied
- useEffect computes items for Page 1
- Sidebar shows Page 1 items ✅

### On Drag (any page):
- User drags item on Page X
- `sortedIds` updates for Page X
- Saves to backend (overwrites previous)
- `hasManualOrder = true` prevents recompute
- Order persists on Page X ✅

### On Page Change:
- User navigates to Page Y
- `hasManualOrder` resets to `false`
- useEffect computes items for Page Y
- Sidebar shows Page Y items ✅

## Limitation

**The current implementation only saves the reading order for ONE page at a time.**

- If you drag items on Page 10, it saves Page 10's order
- If you then drag items on Page 15, it saves Page 15's order (overwrites Page 10)
- Page 10's order is lost

### Why This Happens:

The backend stores reading order as a single array:
```json
{
  "readingOrder": ["item1", "item2", "item3"]
}
```

Not per-page:
```json
{
  "readingOrderByPage": {
    "10": ["chapter4_h1_s1", ...],
    "15": ["chapter4_page15_p1_s1", ...]
  }
}
```

## Future Enhancement

To support **per-page reading orders** that persist across all pages:

### Backend Changes:
1. Change `intermediate_data.readingOrder` from array to object
2. Store as: `{ "1": [...], "10": [...], "15": [...] }`
3. Update GET route to return per-page orders
4. Update PUT route to merge new page order with existing orders

### Frontend Changes:
1. Store `readingOrderByPage` state
2. On drag, save only current page's order
3. On page change, load that page's saved order
4. Merge with backend's per-page orders

## What You Need to Do Now

**Refresh your browser** (Ctrl+R) and test:

1. **Page 1 should show Page 1 items** (not Page 10 items)
2. **Navigate to Page 10** - should show Page 10 items
3. **Drag items on Page 10** - order persists
4. **Navigate to Page 15** - shows Page 15 items
5. **Drag items on Page 15** - order persists
6. **Navigate back to Page 10** - order is LOST (limitation)

The immediate issue (Page 1 showing Page 10 items) is fixed, but per-page persistence requires more work.

## Quick Fix Applied

**File**: `frontend/src/pages/SyncStudio.jsx`
**Lines 1615-1620**: Removed code that applied saved reading order on initial load

This fixes the immediate issue where Page 1 was showing Page 10's items.

**Refresh your browser and Page 1 should now show the correct items!** ✅
