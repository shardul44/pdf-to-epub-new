# Sentence-Level FXL Extra Space Fix

## Problem
When generating sentence-level FXL EPUBs, extra spaces were appearing in the rendered text, causing visual gaps between words and between line fragments.

## Root Causes

### 1. CSS white-space: pre Preserving Extra Spaces
**Location**: `backend/src/utils/epubGenerator.js` - CSS generation

**Issue**: The CSS used `white-space: pre` which preserves ALL whitespace, including multiple consecutive spaces from the PDF extraction.

**Original Code**:
```css
.smil-target, .visible-word {
  white-space: pre;
}
.t {
  white-space: pre;
}
```

**Fix**: Changed to `white-space: normal` to collapse multiple spaces:
```css
.smil-target, .visible-word {
  white-space: normal;
}
.t {
  white-space: normal;
}
```

### 2. Words Not Trimmed During Splitting
**Location**: `backend/src/services/KitabooFxlService.js` around line 1370 and 1515

**Issue**: When splitting content into words, individual words weren't trimmed, so they could have leading/trailing spaces that would be preserved by `white-space: pre`.

**Original Code**:
```javascript
const words = content.split(/\s+/).filter(w => w.length > 0);
const sentenceWords = sentence.split(/\s+/).filter(w => w.length > 0);
```

**Fix**: Added `.trim()` to each word:
```javascript
const words = content.split(/\s+/).filter(w => w.trim().length > 0).map(w => w.trim());
const sentenceWords = sentence.split(/\s+/).filter(w => w.trim().length > 0).map(w => w.trim());
```

### 3. Space Addition Between Zones (epubGenerator.js)
**Location**: `backend/src/utils/epubGenerator.js` around line 598

**Issue**: The XHTML generator was adding spaces between all zones that didn't end with punctuation, including between line fragments of the same sentence.

**Fix**: Added check to prevent space addition for sentence-level fragments that use explicit positioning:
```javascript
const isSentenceLevelFragment = !isWordLevel && useExplicitHere;
const shouldAddSpace = !alreadyHasTrailingSpace && !startsWithPunct(nextContent) && 
  nextContent !== '' && needSpaceBetween && (!endsWithSentencePunct || gapVerySmall) && 
  !isSentenceLevelFragment;
```

### 4. Leading Space Between Groups (epubGenerator.js)
**Location**: `backend/src/utils/epubGenerator.js` around line 430

**Issue**: When zones are grouped for rendering, a leading space was added to the first zone of each new group. For sentence-level FXL, line fragments of the same sentence end up in different groups (because they're on different lines), causing unwanted spaces.

**Fix**: Added check to prevent leading space between line fragments of the same sentence:
```javascript
const isLineFragmentOfSameSentence = lastPrevZone && defaultZone && 
  lastPrevZone.isLineFragment && defaultZone.isLineFragment &&
  lastPrevZone.baseZoneId && defaultZone.baseZoneId &&
  lastPrevZone.baseZoneId === defaultZone.baseZoneId;

const needLeadingSpace = prevGroup && lastPrevContent && !endsWithPunct(lastPrevContent) && 
  firstContent && !startsWithPunct(firstContent) && onSameLineAsPrev && 
  !isLineFragmentOfSameSentence;
```

## How It Works

### The Complete Fix
1. **Word trimming**: Each word is trimmed when split, removing any leading/trailing spaces
2. **Normal whitespace**: CSS uses `white-space: normal` to collapse multiple spaces into one
3. **No inter-zone spaces**: Sentence-level fragments don't get automatic spaces added
4. **No inter-group spaces**: Line fragments of the same sentence don't get leading spaces

## Testing

To verify the fix:

1. **Restart the backend server** to load the updated code:
   ```bash
   cd backend
   npm start
   ```

2. **Regenerate the FXL EPUB**:
   - Open Kitaboo Zoning Studio
   - Select a zone with multi-line text
   - Set sync level to "sentence"
   - Click "Draw at selected level"
   - Publish EPUB

3. **Check XHTML output**:
   - Extract the EPUB (it's a ZIP file)
   - Open an XHTML file
   - Verify text content has single spaces between words
   - Check CSS has `white-space: normal`

4. **Test in Thorium Reader**:
   - Open the EPUB in Thorium Reader
   - Verify text renders without extra spaces
   - Enable Media Overlays (read-aloud)
   - Verify sentence highlighting appears correctly

## Expected Behavior

### Before Fix
- Text rendered with extra spaces: "Horses  are  fast,  too."
- Multiple spaces preserved from PDF
- Spaces added between line fragments

### After Fix
- Text renders with normal spacing: "Horses are fast, too."
- Multiple spaces collapsed to single space
- No extra spaces between line fragments
- Clean, professional appearance

## Related Files
- `backend/src/utils/epubGenerator.js` - XHTML/CSS generation with spacing logic
- `backend/src/services/KitabooFxlService.js` - Sentence splitting and word extraction
- `SENTENCE_LEVEL_HIGHLIGHTING.md` - Documentation on sentence-level highlighting

## Notes
- This fix affects both word-level and sentence-level FXL generation
- The `white-space: normal` change is safe because we use explicit positioning
- Word trimming ensures clean content regardless of PDF extraction quirks
- The fix maintains accurate positioning while improving text rendering
