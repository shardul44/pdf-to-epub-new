# Debug Guide: Reading Order Persistence

## Enhanced Debugging Added

I've added comprehensive console logging to help diagnose the issue. Here's what to check:

## Step-by-Step Debugging

### 1. Open Browser Console
Press `F12` and go to the Console tab

### 2. Drag a Text Block
Watch for these logs in order:

#### Frontend (handleDragEnd):
```javascript
[SyncStudio handleDragEnd] 📦 New order: ["id1", "id2", "id3"]
[SyncStudio handleDragEnd] 🔓 Reset hasLoadedReadingOrder flag
[audioSyncService] 📤 Sending to saveSyncStudio: {segments: [...], readingOrder: [...]}
[SyncStudio handleDragEnd] 💾 Saving X segments and Y reading order items
```

#### Backend (PUT route):
```javascript
[SyncStudio save] 💾 Saving reading order with Y items: ["id1", "id2", "id3"]
[SyncStudio save] 📦 Existing intermediate_data: {...}
[SyncStudio save] 📝 Updated intermediate_data: {readingOrder: [...], ...}
[SyncStudio save] ✅ Saved reading order with Y items for job 123
```

#### Frontend (response):
```javascript
[audioSyncService] 📥 Response from saveSyncStudio: {...}
[SyncStudio handleDragEnd] ✅ Auto-saved reading order after drag: {...}
```

### 3. Refresh Page (F5)
Watch for these logs:

#### Backend (GET route):
```javascript
[SyncStudio GET] 🔍 Checking intermediate_data for job 123: exists
[SyncStudio GET] 📦 Parsed intermediate_data: {readingOrder: [...], ...}
[SyncStudio GET] ✅ Loaded reading order with Y items for job 123
```

#### Frontend (loadContent):
```javascript
[SyncStudio] 🔵 Loading saved reading order: ["id1", "id2", "id3"]
[SyncStudio] ✅ Loaded saved reading order with Y items
```

#### Frontend (useEffect):
```javascript
[SyncStudio useEffect] 🛑 Skipping auto-compute (hasLoadedReadingOrder=true)
```

## Common Issues & Solutions

### Issue 1: No readingOrder in Request
**Symptoms:**
```javascript
[audioSyncService] 📤 Sending to saveSyncStudio: {segments: [...]}
// Missing readingOrder!
```

**Cause:** `readingOrder` is empty or null

**Check:**
- Is `newOrder` populated in `handleDragEnd`?
- Is `sortedIds` state correct?

### Issue 2: Backend Not Saving
**Symptoms:**
```javascript
[SyncStudio save] ⚠️ No readingOrder array in request
// OR
[SyncStudio save] ❌ Failed to save reading order: <error>
```

**Cause:** Backend not receiving data or database error

**Check:**
- Network tab: Is PUT request sending `readingOrder`?
- Backend logs: Any database errors?
- Database: Check `conversion_jobs.intermediate_data` column

### Issue 3: Not Loading on Refresh
**Symptoms:**
```javascript
[SyncStudio GET] 🔍 Checking intermediate_data for job 123: null
// OR
[SyncStudio GET] ⚠️ No readingOrder array in intermediate_data
```

**Cause:** Data not saved to database

**Check:**
- Did save succeed? (Check Issue 2)
- Database: `SELECT intermediate_data FROM conversion_jobs WHERE id = 123`
- Is data actually in database?

### Issue 4: Loading But Still Resetting
**Symptoms:**
```javascript
[SyncStudio] ✅ Loaded saved reading order with Y items
[SyncStudio useEffect] 🔄 Computing default order (hasLoadedReadingOrder=false)
// Flag is false when it should be true!
```

**Cause:** `hasLoadedReadingOrder` flag not being set

**Check:**
- Is `setHasLoadedReadingOrder(true)` being called?
- React DevTools: Check `hasLoadedReadingOrder` state value

### Issue 5: useEffect Overwriting
**Symptoms:**
```javascript
[SyncStudio] ✅ Loaded saved reading order with Y items
[SyncStudio useEffect] 🔄 Computing default order
// Should be skipping!
```

**Cause:** useEffect running before flag is set

**Check:**
- Order of operations in loadContent
- React DevTools: State updates timing

## Network Tab Debugging

### 1. Check PUT Request (Save)
1. Open DevTools → Network tab
2. Drag a block
3. Find: `PUT /api/audio-sync/sync-studio/123`
4. Click → Payload tab
5. **Verify:** `readingOrder` array is present

**Expected:**
```json
{
  "segments": [...],
  "readingOrder": ["id1", "id2", "id3"]
}
```

### 2. Check GET Request (Load)
1. Refresh page
2. Find: `GET /api/audio-sync/sync-studio/123`
3. Click → Response tab
4. **Verify:** `readingOrder` array is present

**Expected:**
```json
{
  "sections": [...],
  "alignment": [...],
  "readingOrder": ["id1", "id2", "id3"]
}
```

## Database Debugging

### Check Saved Data
```sql
SELECT id, intermediate_data 
FROM conversion_jobs 
WHERE id = 123;
```

**Expected:**
```json
{
  "readingOrder": ["id1", "id2", "id3"],
  "readingOrderUpdatedAt": "2026-02-09T12:34:56.789Z"
}
```

**If NULL or empty:**
- Save is failing
- Check backend logs for errors

## React DevTools Debugging

### Check State Values
1. Install React DevTools extension
2. Open DevTools → Components tab
3. Find `SyncStudio` component
4. Check these states:
   - `sortedIds` - Should contain IDs in custom order
   - `hasLoadedReadingOrder` - Should be `true` after load
   - `autoSaveIndicator` - Should be `true` briefly after drag

## Quick Diagnostic Checklist

Run through this checklist and report which step fails:

- [ ] **Step 1:** Drag block → See console log `📦 New order`
- [ ] **Step 2:** See console log `📤 Sending to saveSyncStudio` with `readingOrder`
- [ ] **Step 3:** See backend log `💾 Saving reading order`
- [ ] **Step 4:** See backend log `✅ Saved reading order`
- [ ] **Step 5:** Network tab shows PUT request with `readingOrder`
- [ ] **Step 6:** Database has `intermediate_data` with `readingOrder`
- [ ] **Step 7:** Refresh page
- [ ] **Step 8:** See backend log `✅ Loaded reading order`
- [ ] **Step 9:** See frontend log `✅ Loaded saved reading order`
- [ ] **Step 10:** See frontend log `🛑 Skipping auto-compute`
- [ ] **Step 11:** Order persists in UI

## What to Report

Please share:

1. **Console logs** (all logs with 🔵 ✅ ❌ ⚠️ 💾 📦 🛑 🔄 emojis)
2. **Network tab** (PUT and GET request payloads/responses)
3. **Database query** result for `intermediate_data`
4. **Which step fails** from the checklist above

This will help me identify exactly where the issue is!
