# Testing Guide: Aeneas Reading Order Timing Fix (Reflowable EPUB)

## What Was Fixed

**Problem**: Sidebar showed correct order, but highlighting had wrong timing because text was sent to Aeneas in XHTML order while audio was in sidebar order.

**Solution**: Text is now reordered according to saved reading order BEFORE sending to Aeneas, ensuring accurate timing alignment.

**Scope**: This fix applies to **reflowable EPUBs only**.

## Quick Test Steps

### Test 1: Manual Section Boundaries (Reflowable EPUB)

1. **Open Sync Studio** for a reflowable EPUB job
2. **Drag items** in the sidebar to create a custom order
   - Example: Move item #8 to position 4 (after items 5, 6, 7)
3. **Click "Manual Section Boundaries"** button
4. **Wait for alignment** to complete
5. **Play audio** and watch highlighting

**Expected Results**:
- ✅ Sidebar shows your custom order
- ✅ Highlighting follows audio playback order (matches sidebar)
- ✅ Timing is accurate (no jumps or misalignment)
- ✅ Each item highlights at the correct moment in audio

**Console Logs to Check**:
```
[SyncStudio align] 🔄 Reordered X segments for page Y before Aeneas
```

### Test 2: No Saved Order (Fallback to Sidebar Order)

1. **Open Sync Studio** for a job with existing timing data
2. **Click "Manual Section Boundaries"** without dragging items
3. **Play audio** and watch highlighting

**Expected Results**:
- ✅ Uses sidebar order (timing-based sort from existing syncs)
- ✅ Timing is accurate for sidebar order
- ✅ No errors in console

**Console Logs to Check**:
```
[SyncStudio align] 📊 No saved reading order for page X, sorted Y/Z segments by existing timing (sidebar order)
```

## Detailed Test Case

### Scenario: Items in Wrong XHTML Order

**Setup**:
- Page has 5 items in XHTML: 8, 9, 5, 6, 7
- Audio narration order: 5, 6, 7, 8, 9
- Drag sidebar to match audio: 5, 6, 7, 8, 9

**Before Fix** ❌:
```
Sidebar Order: 5, 6, 7, 8, 9 (correct)
Aeneas Input:  8, 9, 5, 6, 7 (XHTML order - wrong!)
Audio Order:   5, 6, 7, 8, 9 (correct)

Result:
- Item #8 timing: 1:15.95 (should be ~1:22)
- Item #5 timing: 1:22.41 (should be ~1:15)
- Highlighting jumps around incorrectly
```

**After Fix** ✅:
```
Sidebar Order: 5, 6, 7, 8, 9 (correct)
Aeneas Input:  5, 6, 7, 8, 9 (reordered - correct!)
Audio Order:   5, 6, 7, 8, 9 (correct)

Result:
- Item #5 timing: 1:15.95 (correct!)
- Item #8 timing: 1:22.41 (correct!)
- Highlighting follows audio perfectly
```

## What to Look For

### ✅ Success Indicators
- Highlighting follows audio playback smoothly
- No sudden jumps to different parts of the page
- Each item highlights at the correct moment
- Console shows "Reordered X segments before Aeneas"

### ❌ Failure Indicators
- Highlighting jumps around randomly
- Items highlight in wrong order
- Timing doesn't match audio
- Console shows errors about reading order

## Troubleshooting

### Issue: Still seeing wrong timing

**Check**:
1. Did you drag items in sidebar to create custom order?
2. Did reading order auto-save? (green "Reading order saved" message)
3. Check console for "Reordered X segments before Aeneas" log
4. Try refreshing page and re-running alignment

### Issue: Console shows "No saved reading order"

**Solution**:
1. Drag at least one item in sidebar
2. Wait for green "Reading order saved" message
3. Re-run alignment

### Issue: Alignment fails completely

**Check**:
1. Console for error messages
2. Audio file exists and is valid
3. XHTML content is valid
4. Try with a different page/section

## Technical Details

### Where the Fix Happens

**Reflowable EPUB**:
- File: `backend/src/routes/audioSyncRoutes.js`
- Lines: ~375-410
- Before: `alignPlainSegments(sectionPath, segmentsForPage, ...)`
- After: `alignPlainSegments(sectionPath, reorderedSegments, ...)`

### Data Flow

```
1. Extract text from XHTML (XHTML order)
2. Load saved reading order from intermediate_data
3. If saved order exists:
   - Reorder text segments to match saved reading order
4. Else (no saved order):
   - Load existing timing data from database
   - Sort segments by timing (sidebar order)
5. Send reordered text to Aeneas
6. Aeneas aligns reordered text to audio
7. Return accurate timing results
```

### Order Priority

1. **Saved reading order** (highest priority) - User's custom drag-and-drop order
2. **Sidebar order** (fallback) - Existing timing data from previous alignment
3. **XHTML order** (last resort) - Only for new segments without timing data

## Status

✅ **FIX COMPLETE** - Reflowable EPUB manual section boundaries now respect reading order with accurate timing.

## Note

This fix applies to **reflowable EPUBs only**. FXL (fixed-layout) EPUBs are not affected by this change.

