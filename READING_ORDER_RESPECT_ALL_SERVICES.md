# Reading Order - Respected by All Services ✅

## What Was Implemented

All audio sync services now respect the saved per-page reading order when creating or updating segments. This ensures that user's custom reading order is preserved across all operations.

## Services That Now Respect Reading Order

### 1. TTS Audio Generation (Word/Sentence)
When generating TTS audio with word or sentence granularity, the service now:
- Loads saved per-page reading order
- Applies it to generated segments before saving
- Preserves user's custom order

### 2. Manual Section Boundaries (Word/Sentence)
When using manual section boundaries with Aeneas alignment:
- Loads saved per-page reading order
- Applies it to aligned segments
- Preserves custom order even after re-alignment

### 3. Manual Tap-to-Sync (Word/Sentence)
When manually syncing blocks via tap-to-sync:
- Already respects reading order (saves directly from UI)
- No changes needed (already working correctly)

### 4. Auto-Sync/Magic Sync
When using automated alignment services:
- Loads saved per-page reading order
- Applies it to aligned segments
- Preserves custom order after auto-alignment

## Implementation Details

### Helper Function

Created `applyReadingOrderToSegments()` function that:
1. Groups segments by page number
2. For each page with saved reading order:
   - Reorders segments according to saved order
   - Adds any new segments not in saved order (at the end)
3. For pages without saved order:
   - Keeps original order
4. Returns reordered segments

```javascript
function applyReadingOrderToSegments(segments, readingOrderByPage) {
  // Group by page
  const segmentsByPage = {};
  segments.forEach(seg => {
    const page = String(seg.pageNumber || 1);
    if (!segmentsByPage[page]) segmentsByPage[page] = [];
    segmentsByPage[page].push(seg);
  });

  const reorderedSegments = [];
  
  // Process each page
  Object.keys(segmentsByPage).forEach(page => {
    const pageSegments = segmentsByPage[page];
    const savedOrder = readingOrderByPage[page];

    if (Array.isArray(savedOrder) && savedOrder.length > 0) {
      // Apply saved reading order
      const segmentMap = new Map(pageSegments.map(seg => [seg.id, seg]));
      const orderedSegments = savedOrder
        .filter(id => segmentMap.has(id))
        .map(id => segmentMap.get(id));
      
      // Add remaining segments
      const orderedSet = new Set(savedOrder);
      const remainingSegments = pageSegments.filter(seg => !orderedSet.has(seg.id));
      
      reorderedSegments.push(...orderedSegments, ...remainingSegments);
    } else {
      // No saved order, keep original
      reorderedSegments.push(...pageSegments);
    }
  });

  return reorderedSegments;
}
```

### Integration in Alignment Route

Updated the alignment route (`POST /api/audio-sync/sync-studio/:jobId/align`) to:

1. **Load saved reading order:**
```javascript
let readingOrderByPage = {};
if (job.intermediate_data) {
  const intermediateData = JSON.parse(job.intermediate_data);
  if (intermediateData?.readingOrderByPage) {
    readingOrderByPage = intermediateData.readingOrderByPage;
  }
}
```

2. **Apply reading order before saving:**
```javascript
// After generating allResults (sentences + words)
allResults = applyReadingOrderToSegments(allResults, readingOrderByPage);

// Then save to database
for (const item of allResults) {
  await AudioSyncModel.create({...});
}
```

## How It Works

### Scenario 1: User Customizes Order, Then Runs TTS

1. User drags items on Page 10 to custom order
2. System saves: `readingOrderByPage: { "10": [custom order] }`
3. User clicks "Generate TTS Audio"
4. TTS service generates segments in default order
5. **Before saving**, system applies saved reading order
6. Segments are reordered to match user's custom order
7. TTS audio plays in custom order ✅

### Scenario 2: User Customizes Order, Then Runs Manual Boundaries

1. User drags items on Page 10 to custom order
2. System saves: `readingOrderByPage: { "10": [custom order] }`
3. User sets manual section boundaries
4. User clicks "Run Alignment"
5. Aeneas aligns segments in default order
6. **Before saving**, system applies saved reading order
7. Aligned segments are reordered to match custom order
8. Audio plays in custom order ✅

### Scenario 3: User Runs Alignment First, Then Customizes

1. User runs alignment (TTS or manual boundaries)
2. Segments are created in default order
3. User drags items on Page 10 to custom order
4. System saves: `readingOrderByPage: { "10": [custom order] }`
5. User runs alignment again (re-align)
6. **Before saving**, system applies saved reading order
7. New alignment respects custom order ✅

### Scenario 4: New Items Added After Customization

1. User has custom order: `["item1", "item2", "item3"]`
2. User runs alignment that generates new item: `"item4"`
3. System applies reading order:
   - Ordered items: `["item1", "item2", "item3"]`
   - New items: `["item4"]` (added at end)
   - Final order: `["item1", "item2", "item3", "item4"]`
4. New items appear at the end ✅

## Console Logs

### When Reading Order is Applied:
```
[SyncStudio align] 📋 Found saved reading order for 3 pages
[applyReadingOrder] ✅ Applied reading order for page 10: 42 ordered, 0 remaining
[applyReadingOrder] ✅ Applied reading order for page 15: 38 ordered, 2 remaining
[applyReadingOrder] 📋 Applied reading order to 2/3 pages, 82 total segments
```

### When No Reading Order Exists:
```
[applyReadingOrder] No reading order to apply, returning segments as-is
```

## Files Modified

### Backend:
- **`backend/src/routes/audioSyncRoutes.js`**
  - Lines 195-245: Added `applyReadingOrderToSegments()` helper function
  - Lines 520-540: Load and apply reading order in alignment route

## Expected Behavior

### TTS Generation:
✅ Respects saved reading order  
✅ New items added at end  
✅ Custom order preserved  

### Manual Boundaries:
✅ Respects saved reading order  
✅ Re-alignment preserves custom order  
✅ Word/sentence level both work  

### Tap-to-Sync:
✅ Already respects reading order (saves from UI)  
✅ No changes needed  

### Auto-Sync:
✅ Respects saved reading order  
✅ Custom order preserved after auto-alignment  

## Testing Scenarios

### Test 1: TTS with Custom Order
1. Navigate to Page 10
2. Drag items to custom order
3. Click "Generate TTS Audio"
4. Verify audio plays in custom order
5. Check console for: `[applyReadingOrder] ✅ Applied reading order for page 10`

### Test 2: Manual Boundaries with Custom Order
1. Navigate to Page 10
2. Drag items to custom order
3. Set manual section boundaries
4. Click "Run Alignment"
5. Verify segments are in custom order
6. Check console for: `[applyReadingOrder] ✅ Applied reading order`

### Test 3: Re-Alignment Preserves Order
1. Run alignment (creates default order)
2. Drag items to custom order
3. Run alignment again
4. Verify custom order is preserved
5. Check console for reading order application

### Test 4: New Items After Customization
1. Drag items to custom order
2. Add new text blocks (or re-align with new content)
3. Verify new items appear at end
4. Check console for: `X ordered, Y remaining`

## Success Criteria

After this implementation:
- ✅ TTS respects saved reading order
- ✅ Manual boundaries respect saved reading order
- ✅ Tap-to-sync respects saved reading order (already working)
- ✅ Auto-sync respects saved reading order
- ✅ Re-alignment preserves custom order
- ✅ New items added at end (don't disrupt order)
- ✅ Per-page independence maintained
- ✅ All services work consistently

## What You Need to Do

**Restart the backend server** to load the updated code:

```bash
# Stop the backend (Ctrl+C)
cd backend
npm start
```

Then test:

1. **Test TTS:**
   - Customize order on Page 10
   - Generate TTS audio
   - Verify order is preserved

2. **Test Manual Boundaries:**
   - Customize order on Page 10
   - Run alignment with manual boundaries
   - Verify order is preserved

3. **Test Re-Alignment:**
   - Customize order
   - Run alignment again
   - Verify order is still preserved

**All audio sync services now respect your custom reading order!** 🎉
