# Reading Order Persistence - Data Flow Diagram

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         SYNC STUDIO UI                          │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Drag & Drop Segments (DnD Kit)                          │  │
│  │  - User reorders segments by dragging                    │  │
│  │  - handleDragEnd updates sortedIds state                 │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              │                                  │
│                              ▼                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  State: sortedIds                                        │  │
│  │  ["chapter1_h1_s1", "chapter1_p1_s1", ...]              │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ Save Button Click
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND SERVICE LAYER                       │
│                                                                 │
│  audioSyncService.saveSyncStudio(jobId, segments, sortedIds)   │
│                                                                 │
│  PUT /api/audio-sync/sync-studio/:jobId                        │
│  Body: {                                                        │
│    segments: [...],                                             │
│    readingOrder: sortedIds  // Only if non-empty               │
│  }                                                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ HTTP Request
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      BACKEND API ROUTE                          │
│                                                                 │
│  PUT /api/audio-sync/sync-studio/:jobId                        │
│                                                                 │
│  1. Extract readingOrder from request body                     │
│  2. Load existing intermediate_data from job                   │
│  3. Parse JSON (or create new object)                          │
│  4. Update readingOrder field                                  │
│  5. Save back to database                                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ Database Write
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         DATABASE                                │
│                                                                 │
│  Table: conversion_jobs                                         │
│  Column: intermediate_data (LONGTEXT)                           │
│                                                                 │
│  {                                                              │
│    "readingOrder": [                                            │
│      "chapter1_h1_s1",                                          │
│      "chapter1_p1_s1",                                          │
│      "chapter1_p2_s1",                                          │
│      ...                                                        │
│    ],                                                           │
│    "readingOrderUpdatedAt": "2026-02-09T12:34:56.789Z"         │
│  }                                                              │
└─────────────────────────────────────────────────────────────────┘

═══════════════════════════════════════════════════════════════════
                         LOAD FLOW (Reverse)
═══════════════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────────────┐
│                         DATABASE                                │
│                                                                 │
│  Read intermediate_data from conversion_jobs                    │
│  Parse JSON to extract readingOrder array                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ Database Read
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      BACKEND API ROUTE                          │
│                                                                 │
│  GET /api/audio-sync/sync-studio/:jobId                        │
│                                                                 │
│  Response: {                                                    │
│    sections: [...],                                             │
│    audioUrl: "...",                                             │
│    alignment: [...],                                            │
│    readingOrder: ["chapter1_h1_s1", ...]  // From DB           │
│  }                                                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ HTTP Response
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND SERVICE LAYER                       │
│                                                                 │
│  audioSyncService.getSyncStudio(jobId)                          │
│  Returns: syncStudioPayload with readingOrder                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ Component Mount
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         SYNC STUDIO UI                          │
│                                                                 │
│  useEffect(() => {                                              │
│    const loadContent = async () => {                            │
│      const syncStudioRes = await getSyncStudio(jobId);          │
│      if (syncStudioRes.readingOrder) {                          │
│        setSortedIds(syncStudioRes.readingOrder);  // Restore!  │
│      }                                                           │
│    }                                                             │
│  }, [jobId]);                                                   │
│                                                                 │
│  Segments display in saved order ✓                             │
└─────────────────────────────────────────────────────────────────┘
```

## Key Points

### 1. State Management
- **Frontend State:** `sortedIds` (array of segment IDs in display order)
- **Backend Storage:** `intermediate_data` JSON field in `conversion_jobs` table
- **Sync Point:** Save/Load operations

### 2. Data Format
```javascript
// Frontend (sortedIds state)
["chapter1_h1_s1", "chapter1_p1_s1", "chapter1_p2_s1", ...]

// Backend (intermediate_data column)
{
  "readingOrder": ["chapter1_h1_s1", "chapter1_p1_s1", ...],
  "readingOrderUpdatedAt": "2026-02-09T12:34:56.789Z"
}
```

### 3. Backward Compatibility
- If `readingOrder` doesn't exist in DB → segments display in default order
- If `readingOrder` is empty array → segments display in default order
- Existing jobs without reading order continue to work normally

### 4. Error Handling
- Parse errors when reading `intermediate_data` → log warning, continue with empty array
- Save errors → log warning, don't block other save operations
- Missing `intermediate_data` → create new object with reading order

## Console Logs for Debugging

### On Load:
```
[SyncStudio GET] Loaded reading order with 42 items for job 123
[SyncStudio] Loaded saved reading order with 42 items
```

### On Save:
```
[SyncStudio] Saved reading order with 42 items
[SyncStudio save] Saved reading order with 42 items for job 123
```

### On Error:
```
[SyncStudio GET] Failed to parse intermediate_data for reading order: <error>
[SyncStudio save] Failed to save reading order: <error>
```
