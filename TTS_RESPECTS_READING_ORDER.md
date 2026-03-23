# TTS Audio Generation - Respects Reading Order ✅

## What Was Fixed

TTS audio generation now respects the saved per-page reading order. When you customize the order and click "Generate TTS", the audio file itself will have voices in your custom order.

## The Problem

**Before:**
1. User drags items to custom order: `["item2", "item1", "item3"]`
2. User clicks "Generate TTS"
3. TTS generates audio in original order: `["item1", "item2", "item3"]`
4. Audio plays in wrong order ❌

**Why it happened:**
- Frontend sent `textBlocks` from `parsedElements` (original order)
- Backend generated audio in the order it received
- Reading order was only applied to segment metadata, not audio generation

## The Solution

**Now:**
1. User drags items to custom order: `["item2", "item1", "item3"]`
2. User clicks "Generate TTS"
3. Frontend applies saved reading order to `textBlocks` **before** sending to backend
4. Backend generates audio in custom order: `["item2", "item1", "item3"]`
5. Audio plays in custom order ✅

## Implementation

### Frontend Changes

Updated `handleGenerateAudio` in `SyncStudio.jsx` to:

1. **Group elements by page:**
```javascript
const elementsByPage = {};
filtered.forEach(el => {
  const page = String(el.pageNumber || 1);
  if (!elementsByPage[page]) elementsByPage[page] = [];
  elementsByPage[page].push(el);
});
```

2. **Apply saved reading order for each page:**
```javascript
Object.keys(elementsByPage).forEach(page => {
  const pageElements = elementsByPage[page];
  const savedOrder = readingOrderByPage[page];
  
  if (Array.isArray(savedOrder) && savedOrder.length > 0) {
    // Reorder elements according to saved order
    const elementMap = new Map(pageElements.map(el => [el.id, el]));
    const ordered = savedOrder
      .filter(id => elementMap.has(id))
      .map(id => elementMap.get(id));
    
    // Add remaining elements at the end
    const orderedSet = new Set(savedOrder);
    const remaining = pageElements.filter(el => !orderedSet.has(el.id));
    
    orderedElements.push(...ordered, ...remaining);
  } else {
    // No saved order, keep original
    orderedElements.push(...pageElements);
  }
});
```

3. **Send ordered elements to backend:**
```javascript
const textBlocks = orderedElements.map(el => ({
  id: el.id,
  pageNumber: el.pageNumber,
  text: el.text
}));

await audioSyncService.generateAudio(pdfId, jobId, voice, textBlocks, level, speakingRate);
```

### Backend (Already Working)

The backend receives `textBlocks` in the order sent by frontend and generates audio in that order. No backend changes needed for TTS generation itself.

The backend helper function `applyReadingOrderToSegments()` is still used for alignment services (manual boundaries, auto-sync).

## How It Works

### Scenario 1: Customize Order, Then Generate TTS

1. **User on Page 10:**
   - Original order: `["A", "B", "C"]`
   - User drags to: `["C", "A", "B"]`
   - System saves: `readingOrderByPage: { "10": ["C", "A", "B"] }`

2. **User clicks "Generate TTS":**
   - Frontend loads saved order for Page 10
   - Reorders elements: `["C", "A", "B"]`
   - Sends to backend in custom order
   - Backend generates audio: "C... A... B..."
   - Audio plays in custom order ✅

### Scenario 2: Multiple Pages with Custom Orders

1. **User customizes multiple pages:**
   - Page 10: `["C", "A", "B"]`
   - Page 15: `["Y", "X", "Z"]`
   - System saves both orders

2. **User clicks "Generate TTS":**
   - Frontend processes Page 10: applies order `["C", "A", "B"]`
   - Frontend processes Page 15: applies order `["Y", "X", "Z"]`
   - Sends all pages in custom order
   - Backend generates audio: "C... A... B... Y... X... Z..."
   - Audio plays in custom order for all pages ✅

### Scenario 3: New Elements Added

1. **User has custom order:** `["C", "A", "B"]`
2. **New element "D" is added** (e.g., user edits XHTML)
3. **User clicks "Generate TTS":**
   - Frontend applies saved order: `["C", "A", "B"]`
   - Adds new element at end: `["C", "A", "B", "D"]`
   - Backend generates audio in that order
   - New element appears at end ✅

## Console Logs

### When Reading Order is Applied:
```
[handleGenerateAudio] ✅ Applied reading order for page 10: 42 ordered, 0 remaining
[handleGenerateAudio] ✅ Applied reading order for page 15: 38 ordered, 2 remaining
[handleGenerateAudio] 📋 Total elements after applying reading order: 82
```

### When No Reading Order Exists:
```
[handleGenerateAudio] 📋 Total elements after applying reading order: 82
(No per-page logs - uses original order)
```

## Files Modified

### Frontend:
- **`frontend/src/pages/SyncStudio.jsx`**
  - Lines 2137-2240: Updated `handleGenerateAudio` to apply reading order before TTS generation

### Backend:
- No changes needed for TTS generation
- Backend already respects the order of `textBlocks` received from frontend

## Expected Behavior

### TTS Generation:
✅ Respects saved per-page reading order  
✅ Audio file has voices in custom order  
✅ New elements added at end  
✅ Works for word/sentence/paragraph granularity  

### Manual Boundaries:
✅ Already respects reading order (via backend helper)  
✅ Segments reordered after alignment  

### Tap-to-Sync:
✅ Already respects reading order (saves from UI)  

## Testing

### Test 1: Basic Custom Order
1. Navigate to Page 10
2. Drag items to custom order (e.g., move last item to first)
3. Click "Generate TTS"
4. Play audio
5. **Verify:** Audio plays in custom order (last item's voice plays first)

### Test 2: Multiple Pages
1. Customize order on Page 10
2. Customize order on Page 15
3. Click "Generate TTS"
4. Play audio
5. **Verify:** Both pages play in custom order

### Test 3: Word-Level TTS
1. Set granularity to "Word"
2. Customize word order on Page 10
3. Click "Generate TTS"
4. Play audio
5. **Verify:** Words play in custom order

### Test 4: Console Verification
1. Open browser console (F12)
2. Customize order on Page 10
3. Click "Generate TTS"
4. **Look for:** `[handleGenerateAudio] ✅ Applied reading order for page 10`
5. **Verify:** Log shows correct number of ordered items

## Success Criteria

After this fix:
- ✅ TTS audio file has voices in custom order
- ✅ Audio plays in the order you dragged items
- ✅ Works for all granularities (word/sentence/paragraph)
- ✅ Works for multiple pages
- ✅ New elements added at end (don't disrupt order)
- ✅ Console logs confirm reading order application

## What You Need to Do

**Refresh your browser** (Ctrl+R) and test:

1. **Customize order on Page 10:**
   - Drag last item to first position
   
2. **Generate TTS:**
   - Click "Generate TTS"
   - Wait for generation to complete
   
3. **Play audio:**
   - Click play button
   - **Listen:** Audio should play in your custom order
   - Last item's voice should play first ✅

4. **Check console:**
   - Open F12
   - Look for: `[handleGenerateAudio] ✅ Applied reading order for page 10`

**TTS audio now plays in your custom reading order!** 🎉
