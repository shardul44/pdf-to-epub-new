# Sentence-Level FXL Extra Spacing Fix

## Issues Identified

### Issue 1: Duplicate Abbreviations (Page 4)
**Problem**: Text like "Timothy Rasinski, Ph.D." was displaying as "Ph.." with duplicate periods.

**Root Cause**: The PDF extraction splits abbreviations into separate zones:
- "Timothy Rasinski, Ph." (one zone)
- "D." (separate zone)

The previous fix only handled single punctuation marks (`.`, `,`, etc.) but not abbreviations like "D.", "M.", "Ed.".

**Fix Applied**: Updated `backend/src/services/KitabooFxlService.js` (lines ~895-975)
- Added regex to detect abbreviations: `/^[A-Z][a-z]{0,2}\.$/`
- Force merge abbreviations with previous zone (same as punctuation)
- Skip duplicate abbreviations if they already exist at end of current zone

### Issue 2: Extra Spaces Between Words (Pages 10, 11)
**Problem**: Text displays with extra spaces between words, especially visible in center-aligned text.

**Root Cause**: When merging zones, the code wasn't trimming trailing/leading spaces from zone content before concatenating, potentially creating double spaces.

**Fix Applied**: Updated `backend/src/services/KitabooFxlService.js` (lines ~970-980)
- Trim trailing spaces from current zone content using `.trimEnd()`
- Trim leading spaces from next zone content using `.trimStart()`
- Only add a single space between zones when needed (gap > 1.0px)

### Issue 3: XML Space Preservation
**Problem**: `xml:space="preserve"` might be preserving extra whitespace in multi-line sentences.

**Fix Applied**: Updated `backend/src/utils/epubGenerator.js` (line ~540)
- Changed from `xml:space="preserve"` to `xml:space="default"` for sentence-level multi-line text
- This allows the browser to normalize whitespace while still respecting line breaks

## Files Modified

1. `backend/src/services/KitabooFxlService.js`
   - Lines ~895-905: Added abbreviation detection
   - Lines ~945-950: Updated force merge logic for abbreviations
   - Lines ~960-975: Added duplicate abbreviation skip logic
   - Lines ~970-980: Added space trimming during zone merge

2. `backend/src/utils/epubGenerator.js`
   - Line ~540: Changed xml:space attribute for multi-line sentences

## Testing Instructions

1. Backend server has been restarted with the updated code
2. Re-run the high-fidelity job for your PDF
3. Check the following:
   - **Page 4**: "Ph.D.", "M.Ed." should display correctly (no duplicate periods)
   - **Pages 10-11**: Text should have normal spacing between words (no extra spaces)
   - All sentence-level highlighting should work correctly

## Expected Results

### Before Fix:
- "Timothy Rasinski, Ph.." (duplicate period)
- "Conni Medina, M.." (duplicate period)
- "Horses  are  beautiful  animals" (extra spaces)

### After Fix:
- "Timothy Rasinski, Ph.D." ✓
- "Conni Medina, M.Ed." ✓
- "Horses are beautiful animals" ✓

## Technical Details

### Abbreviation Pattern
The regex `/^[A-Z][a-z]{0,2}\.$/` matches:
- Single capital letter + period: "D.", "M.", "A."
- Capital + 1-2 lowercase + period: "Ed.", "Ph.", "Dr."

### Space Trimming Logic
```javascript
const currentContent = (current.content || '').trimEnd();
const zContent = (z.content || '').trimStart();
const needsSpace = gap > 1.0 && currentContent.length > 0 && zContent.length > 0;
current.content = currentContent + (needsSpace ? ' ' : '') + zContent;
```

This ensures:
- No trailing spaces in current zone
- No leading spaces in next zone
- Only one space added between zones when needed
- No space added if either zone is empty

## Next Steps

1. Re-run hi-fi job
2. Verify page 4 has correct abbreviations
3. Verify pages 10-11 have normal spacing
4. Test with other PDFs that have abbreviations or center-aligned text
