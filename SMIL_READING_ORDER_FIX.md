# SMIL Reading Order Fix - Reflowable EPUB Generation

## Problem

When generating reflowable EPUB files with SMIL (audio sync), the SMIL files were not respecting the custom reading order saved in Sync Studio. The audio would play in the document order from the XHTML file, not the custom order the user had arranged.

## Root Cause

The `generateSMILContent` function in `conversionService.js` was building a reading order map from the XHTML document structure, but it wasn't checking for saved reading orders stored in the database (`conversion_jobs.intermediate_data.readingOrderByPage`).

## Solution

### 1. Updated `generateSMILContent` Function Signature

**File:** `backend/src/services/conversionService.js` (line ~5410)

Added a new parameter `savedReadingOrder` to accept the saved reading order for a page:

```javascript
static generateSMILContent(
  pageNumber, 
  syncs, 
  audioFileName, 
  textData, 
  idMapping = {}, 
  xhtmlFileName = null, 
  targetGranularity = null, 
  xhtmlContent = null, 
  savedReadingOrder = null  // NEW PARAMETER
)
```

### 2. Modified Reading Order Priority

**File:** `backend/src/services/conversionService.js` (line ~5420)

Changed the reading order map building logic to prioritize saved reading order:

```javascript
// PRIORITY 1: Use saved reading order from database if available
if (savedReadingOrder && Array.isArray(savedReadingOrder) && savedReadingOrder.length > 0) {
  savedReadingOrder.forEach((id, index) => {
    readingOrderMap.set(id, index);
  });
  console.log(`[SMIL Page ${pageNumber}] Using saved reading order with ${readingOrderMap.size} elements`);
}
// PRIORITY 2: Build from XHTML if available (for reference, but will use sidebar sort logic as fallback)
else if (xhtmlContent) {
  // ... existing XHTML parsing logic
}
```

### 3. Updated Fallback Sort Logic to Match Sidebar

**File:** `backend/src/services/conversionService.js` (line ~5720)

**CRITICAL CHANGE:** When no saved reading order exists, the SMIL generation now uses the **same sort logic as the frontend sidebar** instead of XHTML document order:

```javascript
// Fallback: Use same sort logic as frontend sidebar (status-based, then timing)
// This ensures SMIL order matches sidebar order even without saved reading order

const getStatus = (sync) => {
  const notes = sync.notes || '';
  if (notes.includes('shouldRead: false') || notes.includes('Read-aloud: disabled')) {
    return 'SKIPPED';
  }
  const hasValidTiming = (sync.start_time ?? sync.startTime ?? -1) >= 0 && 
                         (sync.end_time ?? sync.endTime ?? -1) > (sync.start_time ?? sync.startTime ?? 0);
  return hasValidTiming ? 'SYNCED' : 'UNSYNCED';
};

const statusA = getStatus(a);
const statusB = getStatus(b);

// SKIPPED items go to the end
if (statusA === 'SKIPPED' && statusB !== 'SKIPPED') return 1;
if (statusA !== 'SKIPPED' && statusB === 'SKIPPED') return -1;

// UNSYNCED items go after SYNCED but before SKIPPED
if (statusA === 'UNSYNCED' && statusB !== 'UNSYNCED' && statusB !== 'SKIPPED') return 1;
if (statusA !== 'UNSYNCED' && statusB === 'UNSYNCED' && statusA !== 'SKIPPED') return -1;

// For items with same status, sort by start time (audio playback order)
const startA = Number(a.start_time ?? a.startTime ?? a.clipBegin ?? 0);
const startB = Number(b.start_time ?? b.startTime ?? b.clipBegin ?? 0);
return startA - startB;
```

This matches the frontend's default sort logic in `SyncStudio.jsx` (lines 260-270).

### 4. Updated All `generateSMILContent` Calls

Updated all calls to `generateSMILContent` in `regenerateEpub` function to load and pass the saved reading order:

#### Call 1 (line ~2490)
```javascript
// Load saved reading order for this page
let savedReadingOrder = null;
try {
  const intermediateData = job.intermediate_data;
  if (intermediateData) {
    const parsed = typeof intermediateData === 'string' ? JSON.parse(intermediateData) : intermediateData;
    if (parsed.readingOrderByPage && parsed.readingOrderByPage[String(page.pageNumber)]) {
      savedReadingOrder = parsed.readingOrderByPage[String(page.pageNumber)];
      console.log(`[Job ${jobId}] Using saved reading order for page ${page.pageNumber} (${savedReadingOrder.length} items)`);
    }
  }
} catch (err) {
  console.warn(`[Job ${jobId}] Could not load saved reading order for page ${page.pageNumber}:`, err.message);
}

const smilContent = this.generateSMILContent(
  page.pageNumber,
  pageSyncs,
  audioFileName,
  null,
  {},
  page.xhtmlFileName,
  null,
  xhtmlContent,
  savedReadingOrder  // Pass saved reading order
);
```

#### Call 2 (line ~3144)
Similar loading logic added before the call.

#### Call 3 (line ~3505)
Similar loading logic added before the call.

#### Call 4 (line ~3616)
This call is in a loop that processes multiple pages. Added reading order loading before the loop:

```javascript
// Load saved reading order from intermediate_data
let readingOrderByPage = {};
try {
  const intermediateData = job.intermediate_data;
  if (intermediateData) {
    const parsed = typeof intermediateData === 'string' ? JSON.parse(intermediateData) : intermediateData;
    if (parsed.readingOrderByPage) {
      readingOrderByPage = parsed.readingOrderByPage;
      console.log(`[Job ${jobId}] Loaded saved reading order for ${Object.keys(readingOrderByPage).length} pages`);
    }
  }
} catch (err) {
  console.warn(`[Job ${jobId}] Could not load saved reading order:`, err.message);
}

// Then in the loop:
const savedReadingOrder = readingOrderByPage[String(pageNum)] || null;
const smilContent = this.generateSMILContent(
  parseInt(pageNum), 
  pageSyncs, 
  audioFileName, 
  textData, 
  pageIdMapping, 
  pageXhtmlFileName, 
  granularity, 
  pageXhtmlContent, 
  savedReadingOrder  // Pass saved reading order
);
```

## How It Works

### Reading Order Priority (3 Levels):

1. **Saved Reading Order** (highest priority)
   - User manually drags items in sidebar
   - Order is saved to database
   - SMIL uses this exact order

2. **Sidebar Default Sort** (fallback when no saved order)
   - Same logic as frontend sidebar
   - Sort by status: SYNCED → UNSYNCED → SKIPPED
   - Within same status, sort by audio timing (start time)
   - **This ensures SMIL matches what user sees in sidebar**

3. **XHTML Document Order** (legacy, no longer used as fallback)
   - Previously used when no saved order existed
   - Now replaced by sidebar sort logic for consistency

### Flow:

1. **User reorders items** in Sync Studio sidebar (drag and drop)
2. **Reading order is auto-saved** to `conversion_jobs.intermediate_data.readingOrderByPage` as:
   ```json
   {
     "readingOrderByPage": {
       "1": ["page1_s1", "page1_s3", "page1_s2", ...],
       "2": ["page2_s1", "page2_s2", ...],
       ...
     }
   }
   ```
3. **User clicks "Save & Regenerate EPUB"**
4. **Backend loads saved reading order** from database
5. **SMIL generation:**
   - If saved order exists → use it
   - If no saved order → use sidebar sort logic (status + timing)
   - ~~If no saved order → use XHTML document order~~ (OLD BEHAVIOR)
6. **EPUB plays audio in correct order** when opened in a reader

## Testing

### Test Steps:
1. Open Sync Studio for a job
2. Drag and drop items in the sidebar to create a custom order
3. Verify "Reading order saved" indicator appears
4. Click "Save & Regenerate EPUB"
5. Download and open the EPUB in a reader (e.g., Thorium, Apple Books)
6. Play the audio and verify it follows your custom order

### Expected Behavior:
- Audio should play in the exact order shown in the Sync Studio sidebar
- Each page should have its own independent reading order
- If no custom order is saved, it should fall back to document order

## Files Modified

1. **backend/src/services/conversionService.js**
   - Modified `generateSMILContent` function signature (added `savedReadingOrder` parameter)
   - Updated reading order map building logic (prioritize saved order)
   - Updated all 4 calls to `generateSMILContent` in `regenerateEpub` function

## Benefits

- ✅ SMIL files now respect custom reading order (when saved)
- ✅ **SMIL files match sidebar order even without manual reordering**
- ✅ Audio plays in the order user sees in Sync Studio
- ✅ Per-page reading order is preserved
- ✅ Consistent behavior: SMIL always matches sidebar display
- ✅ No more confusion from XHTML document order vs sidebar order
- ✅ Works for all granularity levels (word, sentence, paragraph)

## Related Features

This fix complements the existing reading order features:
- Auto-save reading order on drag and drop (frontend)
- Per-page reading order persistence (backend API)
- TTS generation respecting reading order (audio generation)
- All audio sync services respecting reading order (alignment, tap-to-sync, etc.)
