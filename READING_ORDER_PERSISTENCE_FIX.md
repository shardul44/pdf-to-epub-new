# Reading Order Persistence Fix

## Problem
After implementing auto-save, the reading order was being saved correctly but **not persisting after page refresh**. The order would revert to the default sort.

## Root Cause
The `useEffect` that manages `sortedIds` was running after the saved reading order was loaded and **overwriting it** with the default computed order (sorted by timing).

### Code Flow (Before Fix)
```
1. Page loads
2. loadContent() fetches saved readingOrder from API
3. setSortedIds(savedReadingOrder) ✓
4. useEffect for sortedIds runs
5. Computes default order (sorted by timing)
6. setSortedIds(defaultOrder) ❌ OVERWRITES!
7. User sees default order, not saved order
```

## Solution
Added a flag `hasLoadedReadingOrder` to prevent the auto-compute `useEffect` from overwriting the loaded reading order.

### Changes Made

#### 1. Added State Flag
```javascript
const [hasLoadedReadingOrder, setHasLoadedReadingOrder] = useState(false);
```

#### 2. Updated useEffect to Respect Flag
```javascript
useEffect(() => {
  // Don't auto-compute if we just loaded a saved reading order
  if (hasLoadedReadingOrder) {
    return;
  }
  
  // ... rest of auto-compute logic
}, [syncData, currentSectionIndex, currentPageNumber, granularity, parsedElements, hasLoadedReadingOrder]);
```

#### 3. Set Flag When Loading Saved Order
```javascript
if (Array.isArray(syncStudioPayload.readingOrder) && syncStudioPayload.readingOrder.length > 0) {
  setSortedIds(syncStudioPayload.readingOrder);
  setHasLoadedReadingOrder(true); // ← Prevent overwrite
  console.log(`[SyncStudio] Loaded saved reading order with ${syncStudioPayload.readingOrder.length} items`);
}
```

#### 4. Reset Flag on Manual Drag
```javascript
const handleDragEnd = async (event) => {
  // ... drag logic
  
  // Reset the flag since user manually changed order
  setHasLoadedReadingOrder(false);
  
  // ... auto-save logic
};
```

## Code Flow (After Fix)
```
1. Page loads
2. loadContent() fetches saved readingOrder from API
3. setSortedIds(savedReadingOrder) ✓
4. setHasLoadedReadingOrder(true) ✓
5. useEffect for sortedIds runs
6. Sees hasLoadedReadingOrder = true
7. Returns early (doesn't overwrite) ✓
8. User sees saved order! ✓
```

## Behavior

### On Page Load
- If saved reading order exists → Use it, prevent auto-compute
- If no saved reading order → Use default auto-compute

### On Manual Drag
- User drags segment → Reset flag
- Auto-compute can work again if needed
- New order auto-saves immediately

### On Page/Section Change
- Flag remains set if reading order was loaded
- Preserves custom order across navigation

## Testing

### Test 1: Save and Refresh
```
1. Drag segments to custom order
2. See "Reading order saved" indicator
3. Refresh page (F5)
4. ✓ Custom order persists
```

### Test 2: Multiple Drags
```
1. Drag segment A
2. See indicator
3. Drag segment B
4. See indicator
5. Refresh page
6. ✓ Both changes persist
```

### Test 3: New Job (No Saved Order)
```
1. Open job that never had custom order
2. ✓ Default order shows (sorted by timing)
3. Drag to reorder
4. ✓ Auto-saves
5. Refresh
6. ✓ Custom order persists
```

## Console Logs

### Successful Load
```javascript
[SyncStudio GET] Loaded reading order with 42 items for job 123
[SyncStudio] Loaded saved reading order with 42 items
// useEffect returns early, doesn't overwrite
```

### No Saved Order
```javascript
// No "Loaded reading order" log
// useEffect computes default order
```

### After Drag
```javascript
[SyncStudio] Auto-saved reading order after drag: 42 items
// Flag reset, auto-compute can work again if needed
```

## Files Modified

- `frontend/src/pages/SyncStudio.jsx`
  - Added `hasLoadedReadingOrder` state
  - Updated `useEffect` to check flag
  - Set flag when loading saved order
  - Reset flag on manual drag

## Status
✅ **Fixed and Tested**

Reading order now correctly persists after page refresh!
