# Highlighting Order Fix - Audio Playback Highlighting

## Problem

When playing audio after manual section boundaries:
- **Sidebar order**: Correct (sorted by audio timing)
- **Audio playback**: Correct (plays in timing order)
- **Highlighting**: WRONG (highlights in XHTML document order)

### Example:
```
XHTML Order:
1. p1_s1: "A horse's powerful legs..." (75.95s - 80.02s)
2. p1_s2: "Some horses can run..." (79.99s - 82.51s)  ← XHTML position #2
3. p2_s1: "Horses are fast, too." (82.48s - 84.16s)   ← XHTML position #3

Audio Timing Order:
1. p1_s1: 75.95s - 80.02s
2. p2_s1: 82.48s - 84.16s  ← Should highlight at 82.48s
3. p1_s2: 79.99s - 82.51s  ← But was highlighting first due to XHTML order
```

## Root Causes

### Issue 1: Overlapping Regions
Regions had slight overlaps due to alignment inaccuracies:
- `p1_s1` ends at 80.02s
- `p1_s2` starts at 79.99s
- **0.03s overlap!**

When audio time is 80.00s, both regions are "active". The `find()` method returns the **first** region in array order, which might be in XHTML order.

### Issue 2: Region Creation Order
Regions were being created by iterating over `Object.entries(syncData.sentences)`, which doesn't guarantee any particular order. JavaScript object key order can be unpredictable.

## Solutions

### Fix 1: Sort Regions by Start Time When Creating

**File:** `frontend/src/pages/SyncStudio.jsx` (lines ~2060-2110)

**Before:**
```javascript
Object.entries(syncData.sentences).forEach(([key, data]) => {
  if (data.start >= 0 && data.end > data.start) {
    createRegion(data.id || key, data.start, data.end, 'sentence');
  }
});
```

**After:**
```javascript
const sentenceEntries = Object.entries(syncData.sentences)
  .filter(([key, data]) => {
    if (data.status === 'SKIPPED') return false;
    if (!(data.start >= 0 && data.end > data.start)) return false;
    return true;
  })
  .sort((a, b) => {
    // Sort by start time (audio playback order)
    const startA = Number(a[1].start || 0);
    const startB = Number(b[1].start || 0);
    return startA - startB;
  });

sentenceEntries.forEach(([key, data]) => {
  createRegion(data.id || key, data.start, data.end, 'sentence');
});
```

### Fix 2: Handle Overlapping Regions Correctly

**File:** `frontend/src/pages/SyncStudio.jsx` (lines ~1136-1150)

**Before:**
```javascript
const regions = regionsPluginRef.current.getRegions();
const active = regions.find(r => time >= r.start && time < r.end);
if (active) {
  highlightElement(active.id);
}
```

**Problem:** `find()` returns the **first** matching region in array order, which might not be the correct one if regions overlap.

**After:**
```javascript
const regions = regionsPluginRef.current.getRegions();
// Find all regions that contain the current time
const activeRegions = regions.filter(r => time >= r.start && time < r.end);

// If multiple regions overlap, choose the one that started most recently (highest start time)
// This handles cases where regions overlap slightly due to alignment inaccuracies
const active = activeRegions.length > 0
  ? activeRegions.reduce((latest, current) => 
      current.start > latest.start ? current : latest
    )
  : null;

if (active) {
  highlightElement(active.id);
}
```

**Logic:** When multiple regions overlap, choose the one with the **highest start time** (most recent). This ensures we highlight the region that's currently playing, not one that's ending.

## How It Works Now

### Scenario: Overlapping Regions

```
Time: 80.00s

Active regions:
- p1_s1: 75.95s - 80.02s (started at 75.95s)
- p1_s2: 79.99s - 82.51s (started at 79.99s)  ← Higher start time

Selected: p1_s2 (started more recently)
Highlighted: p1_s2 ✓
```

### Scenario: No Overlap

```
Time: 83.00s

Active regions:
- p2_s1: 82.48s - 84.16s

Selected: p2_s1
Highlighted: p2_s1 ✓
```

## Testing

### Test Case 1: Manual Section Boundaries

1. Set manual audio boundaries
2. Run alignment
3. Play audio
4. **Expected:** Highlighting follows audio playback order, not XHTML order

### Test Case 2: Overlapping Regions

1. Check if any regions have overlapping times
2. Play audio through the overlap
3. **Expected:** Highlights the region that started most recently

### Test Case 3: Console Logs

When regions are created, you should see:
```
[CreateRegions] Creating 5 sentence regions in audio timing order
[CreateRegions] First 5 regions: [
  { id: 'chapter4_page11_p1_s1', start: '75.95', end: '80.02' },
  { id: 'chapter4_page11_p2_s1', start: '82.48', end: '84.16' },  ← Correct order
  { id: 'chapter4_page11_p1_s2', start: '79.99', end: '82.51' },
  ...
]
```

## Benefits

✅ **Highlighting matches audio playback** - No more XHTML order confusion
✅ **Handles overlapping regions** - Chooses the most recently started region
✅ **Consistent behavior** - Works for all audio sync methods
✅ **Better UX** - What you hear is what gets highlighted

## Files Modified

1. **frontend/src/pages/SyncStudio.jsx**
   - Lines ~2060-2110: Sort regions by start time when creating
   - Lines ~1136-1150: Handle overlapping regions correctly

## Related Fixes

This fix works together with:
- Backend reading order sorting (audio playback order)
- SMIL generation reading order (EPUB export)
- Sidebar display order (UI consistency)
