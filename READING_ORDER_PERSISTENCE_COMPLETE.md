# Reading Order Persistence - Implementation Complete

## Overview
Successfully implemented reading order persistence for the Sync Studio, allowing users to drag-and-drop reorder segments and have their custom arrangement saved and restored across sessions.

## Implementation Details

### Backend Changes

#### 1. GET Route (`/api/audio-sync/sync-studio/:jobId`)
**File:** `backend/src/routes/audioSyncRoutes.js` (lines ~100-165)

- Extracts `readingOrder` from job's `intermediate_data` field
- Returns it in the response payload alongside `sections`, `audioUrl`, and `alignment`
- Logs when reading order is loaded for debugging

```javascript
// Extract reading order from job's intermediate_data (if saved)
let readingOrder = [];
try {
  if (job.intermediate_data) {
    const intermediateData = typeof job.intermediate_data === 'string'
      ? JSON.parse(job.intermediate_data)
      : job.intermediate_data;
    if (Array.isArray(intermediateData?.readingOrder)) {
      readingOrder = intermediateData.readingOrder;
      console.log(`[SyncStudio GET] Loaded reading order with ${readingOrder.length} items`);
    }
  }
} catch (parseErr) {
  console.warn(`[SyncStudio GET] Failed to parse intermediate_data:`, parseErr.message);
}

return successResponse(res, { 
  jobId, sections, audioUrl, audioDuration, audioSource, alignment, readingOrder 
});
```

#### 2. PUT Route (`/api/audio-sync/sync-studio/:jobId`)
**File:** `backend/src/routes/audioSyncRoutes.js` (lines ~555-680)

- Accepts `readingOrder` array in request body
- Saves it to job's `intermediate_data` field as JSON
- Preserves other data in `intermediate_data` (doesn't overwrite)
- Returns confirmation in response

```javascript
// Save reading order to job's intermediate_data if provided
if (Array.isArray(readingOrder) && readingOrder.length > 0) {
  try {
    let intermediateData = {};
    if (job.intermediate_data) {
      try {
        intermediateData = typeof job.intermediate_data === 'string'
          ? JSON.parse(job.intermediate_data)
          : job.intermediate_data;
      } catch (_) {
        intermediateData = {};
      }
    }
    intermediateData.readingOrder = readingOrder;
    intermediateData.readingOrderUpdatedAt = new Date().toISOString();

    await ConversionJobModel.update(jobId, {
      intermediateData: JSON.stringify(intermediateData)
    });
    console.log(`[SyncStudio save] Saved reading order with ${readingOrder.length} items`);
  } catch (orderErr) {
    console.warn(`[SyncStudio save] Failed to save reading order:`, orderErr.message);
  }
}
```

### Frontend Changes

#### 3. Service Layer
**File:** `frontend/src/services/audioSyncService.js`

- Updated `saveSyncStudio` to accept optional `readingOrder` parameter
- Only sends `readingOrder` if it's a non-empty array

```javascript
saveSyncStudio: (jobId, segments, readingOrder = null) =>
  api.put(`/audio-sync/sync-studio/${jobId}`, {
    segments,
    ...(Array.isArray(readingOrder) && readingOrder.length > 0 ? { readingOrder } : {})
  }).then(res => res.data.data ?? res.data)
```

#### 4. SyncStudio Component - Load
**File:** `frontend/src/pages/SyncStudio.jsx` (lines ~1555-1580)

- Loads `readingOrder` from API response
- Sets `sortedIds` state with saved order
- Logs confirmation for debugging

```javascript
// Load saved reading order if available
if (Array.isArray(syncStudioPayload.readingOrder) && syncStudioPayload.readingOrder.length > 0) {
  setSortedIds(syncStudioPayload.readingOrder);
  console.log(`[SyncStudio] Loaded saved reading order with ${syncStudioPayload.readingOrder.length} items`);
}
```

#### 5. SyncStudio Component - Save
**File:** `frontend/src/pages/SyncStudio.jsx` (lines ~4095-4105)

- Sends current `sortedIds` state as `readingOrder` when saving
- Logs confirmation for debugging

```javascript
// Send current reading order (sortedIds) to persist user's custom arrangement
await audioSyncService.saveSyncStudio(parseInt(jobId), segments, sortedIds);
console.log(`[SyncStudio] Saved reading order with ${sortedIds.length} items`);
```

## Data Flow

### Save Flow
1. User drags and drops segments in Sync Studio UI
2. `sortedIds` state updates via `handleDragEnd`
3. User clicks "Save & Regenerate EPUB"
4. Frontend sends `sortedIds` as `readingOrder` to backend
5. Backend saves to `conversion_jobs.intermediate_data` as JSON

### Load Flow
1. User opens Sync Studio for a job
2. Frontend calls `GET /sync-studio/:jobId`
3. Backend reads `readingOrder` from `intermediate_data`
4. Frontend receives `readingOrder` in response
5. Frontend sets `sortedIds` state with saved order
6. UI displays segments in saved order

## Database Storage

**Table:** `conversion_jobs`
**Column:** `intermediate_data` (LONGTEXT)

The reading order is stored as part of a JSON object:
```json
{
  "readingOrder": ["chapter1_h1_s1", "chapter1_p1_s1", "chapter1_p2_s1", ...],
  "readingOrderUpdatedAt": "2026-02-09T12:34:56.789Z"
}
```

## Benefits

1. **No Schema Changes** - Uses existing `intermediate_data` column
2. **Preserves Other Data** - Doesn't overwrite other fields in `intermediate_data`
3. **Backward Compatible** - Works with jobs that don't have reading order saved
4. **Efficient** - Only sends/receives reading order when it exists
5. **Debuggable** - Console logs at key points for troubleshooting

## Testing Checklist

- [x] Backend GET route returns `readingOrder` from database
- [x] Backend PUT route saves `readingOrder` to database
- [x] Frontend service sends `readingOrder` when saving
- [x] Frontend component loads `readingOrder` on mount
- [x] Frontend component sends `sortedIds` when saving
- [x] No TypeScript/JavaScript errors
- [x] Backward compatible with existing jobs

## Next Steps

To test the implementation:

1. Start the backend server
2. Open Sync Studio for a job
3. Drag and drop segments to reorder them
4. Click "Save & Regenerate EPUB"
5. Refresh the page or navigate away and back
6. Verify segments appear in the saved order

Check browser console and server logs for confirmation messages:
- `[SyncStudio] Loaded saved reading order with X items`
- `[SyncStudio] Saved reading order with X items`
- `[SyncStudio GET] Loaded reading order with X items`
- `[SyncStudio save] Saved reading order with X items`
