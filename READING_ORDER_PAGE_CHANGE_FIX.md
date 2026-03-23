# Reading Order - Page Change Fix ✅

## Problem

After implementing the `hasManualOrder` flag to prevent drag order from reverting, a new issue appeared:

**The right sidebar got "stuck" and wouldn't update when changing pages.**

For example:
- You're viewing Page 10 (Horses book cover)
- But the sidebar still shows "Page 26 Sync" with Page 26's text blocks
- Changing pages doesn't update the sidebar

## Root Cause

The `hasManualOrder` flag was preventing the `useEffect` from recomputing `sortedIds` when the page changed.

### How It Happened:

1. User drags an item on Page 26 → `hasManualOrder = true`
2. User navigates to Page 10 → `currentPageNumber` changes
3. `useEffect` runs but sees `hasManualOrder = true`
4. `useEffect` skips recompute (to preserve manual order)
5. Sidebar still shows Page 26 items instead of Page 10 items

### The Logic Conflict:

- **Within a page**: We want `hasManualOrder = true` to prevent drag order from reverting
- **Between pages**: We want `hasManualOrder = false` to allow recompute for the new page

## Solution

Added a separate `useEffect` that resets `hasManualOrder` when the page/section changes:

```javascript
// Reset manual order flag when page/section changes (allow recompute for new page)
useEffect(() => {
  if (hasManualOrder) {
    console.log(`[SyncStudio] 🔄 Page/section changed, resetting hasManualOrder to allow recompute`);
    setHasManualOrder(false);
  }
}, [currentSectionIndex, currentPageNumber]);
```

### How It Works:

1. **On drag** (within same page):
   - `hasManualOrder = true`
   - Prevents recompute
   - Order stays as dragged ✅

2. **On page change**:
   - New `useEffect` detects page change
   - Resets `hasManualOrder = false`
   - Main `useEffect` can now recompute for new page
   - Sidebar updates with new page's items ✅

3. **On subsequent drag** (on new page):
   - `hasManualOrder = true` again
   - Prevents recompute on new page
   - Order stays as dragged ✅

## Expected Behavior

### Within Same Page:
✅ Drag a text block → Order updates immediately  
✅ Order stays as dragged (no revert)  
✅ Multiple drags work correctly  
✅ Green "Reading order saved" indicator appears  

### Between Pages:
✅ Change page → Sidebar updates to show new page's items  
✅ Page number in header updates correctly  
✅ Text blocks list updates to new page  
✅ Manual order from previous page is saved  

### After Page Change:
✅ Can drag items on new page  
✅ New page's order persists  
✅ Previous page's order still saved  
✅ Each page has independent reading order  

## Files Modified

- **`frontend/src/pages/SyncStudio.jsx`**
  - Lines 272-278: Added new `useEffect` to reset `hasManualOrder` on page change
  - Dependencies: `[currentSectionIndex, currentPageNumber]`

## What You Need to Do

**Just refresh your browser** to load the updated code:
- Normal refresh: `Ctrl + R` or `F5`
- Hard refresh (if needed): `Ctrl + Shift + R`

Then test:

1. **Test page change:**
   - Navigate to Page 10
   - Sidebar should show "Page 10 Sync" with Page 10 items
   - Navigate to Page 26
   - Sidebar should show "Page 26 Sync" with Page 26 items

2. **Test drag within page:**
   - Drag a text block on Page 10
   - Order should update immediately
   - Should NOT revert

3. **Test drag + page change:**
   - Drag items on Page 10
   - Navigate to Page 26
   - Sidebar should update to Page 26 items
   - Navigate back to Page 10
   - Page 10 should still have your dragged order

## Technical Details

### The Two useEffects:

**Main useEffect** (lines 214-270):
- Computes `sortedIds` based on current page/section
- Skips if `hasLoadedReadingOrder` OR `hasManualOrder` is true
- Dependencies: `[syncData, currentSectionIndex, currentPageNumber, granularity, parsedElements, hasLoadedReadingOrder, hasManualOrder]`

**Page Change useEffect** (lines 272-278):
- Resets `hasManualOrder` when page/section changes
- Allows main useEffect to recompute for new page
- Dependencies: `[currentSectionIndex, currentPageNumber]`

### Why This Works:

1. Page changes → Page change useEffect runs first
2. Sets `hasManualOrder = false`
3. Main useEffect runs (triggered by page change dependency)
4. Sees `hasManualOrder = false` → recomputes for new page
5. Sidebar updates with new page's items ✅

## Success Criteria

After this fix:
- ✅ Sidebar updates when changing pages
- ✅ Page number in header is correct
- ✅ Text blocks list shows current page's items
- ✅ Drag order persists within same page
- ✅ Each page has independent reading order
- ✅ All reading orders are saved to backend

**The sidebar should now update correctly when changing pages!** 🎉
