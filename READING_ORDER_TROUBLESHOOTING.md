# Reading Order Persistence - Troubleshooting Guide

## Current Status

✅ **Backend is working correctly** - Logs confirm:
- GET route returns reading order with 42 items
- PUT route saves reading order successfully
- Data is persisted in `conversion_jobs.intermediate_data` JSON field

❌ **Frontend is NOT loading the saved reading order** - Issue:
- After page refresh, reading order reverts to default sort
- Missing frontend debug logs suggest code changes haven't been picked up by browser

## Root Cause

The most likely issue is **browser cache** preventing updated frontend code from running.

## Solution Steps

### Step 1: Hard Refresh Browser (MOST IMPORTANT)

The frontend code has been updated with debugging logs, but your browser may be serving cached JavaScript.

**Do a HARD REFRESH:**
- **Windows/Linux**: `Ctrl + Shift + R`
- **Mac**: `Cmd + Shift + R`
- **Alternative**: Open DevTools (F12) → Right-click refresh button → "Empty Cache and Hard Reload"

### Step 2: Verify Frontend Logs

After hard refresh, open browser console (F12) and look for these logs when loading Sync Studio:

**Expected logs on page load:**
```
[SyncStudio] 🔍 syncStudioPayload: {sections: [...], alignment: [...], readingOrder: [...]}
[SyncStudio] 🔍 readingOrder in payload: [42 items array]
[SyncStudio] 🔵 Loading saved reading order: [array of IDs]
[SyncStudio] ✅ Loaded saved reading order with 42 items
[SyncStudio useEffect] 🛑 Skipping auto-compute (hasLoadedReadingOrder=true)
```

**If you see these logs** → Reading order should now persist! ✅

**If you DON'T see these logs** → Continue to Step 3

### Step 3: Use Debug Tool

Open the debug tool in your browser:
```
http://localhost:5173/debug-reading-order.html
```

This tool will:
1. Test the GET API directly to verify backend is returning reading order
2. Test the SAVE API to verify backend can save reading order
3. Help clear browser cache

**What to check:**
- Does GET API show `readingOrder` in the response?
- Does the reading order have 42 items?
- If yes → Frontend code issue (continue to Step 4)
- If no → Backend issue (check backend logs)

### Step 4: Restart Vite Dev Server

If hard refresh didn't work, the Vite dev server might need a restart:

```bash
# Stop the frontend dev server (Ctrl+C in the terminal)
# Then restart it:
cd frontend
npm run dev
```

After restart, do another hard refresh (Ctrl+Shift+R).

### Step 5: Check for Code Path Issue

If logs still don't appear, there might be a code path issue. Check browser console for:

```
[SyncStudio] Using Sync Studio API: sections X alignment Y
```

**If alignment is 0** → The code is taking a fallback path that doesn't load reading order.

This would mean the `if (syncStudioPayload?.alignment?.length > 0)` condition at line 1601 is false, so the reading order loading code (lines 1627-1636) never executes.

**Solution**: Move reading order loading code OUTSIDE the alignment check.

### Step 6: Verify Auto-Save is Working

After loading works, test auto-save:

1. Drag and drop a text block to reorder
2. Look for these logs in console:
   ```
   [SyncStudio handleDragEnd] 📦 New order: [array]
   [SyncStudio handleDragEnd] 💾 Saving X segments and Y reading order items
   [SyncStudio handleDragEnd] ✅ Auto-saved reading order after drag
   ```
3. You should see a green "Reading order saved" indicator for 2 seconds
4. Refresh page (Ctrl+R) and verify order persists

## Backend Verification

If you suspect backend issues, check backend console for these logs:

**On GET request:**
```
[SyncStudio GET] 🔍 Checking intermediate_data for job 184: exists
[SyncStudio GET] 📦 Parsed intermediate_data: {readingOrder: [...]}
[SyncStudio GET] ✅ Loaded reading order with 42 items for job 184
```

**On PUT request (after drag):**
```
[SyncStudio PUT] 💾 Saving reading order with 42 items for job 184
[SyncStudio PUT] ✅ Saved reading order successfully
```

## Common Issues

### Issue 1: "No saved reading order found in payload"

**Cause**: Backend is not returning reading order in API response.

**Check**:
1. Backend logs show reading order being loaded?
2. Use debug tool to verify GET API response
3. Check database: `SELECT intermediate_data FROM conversion_jobs WHERE id = 184`

### Issue 2: Reading order loads but gets overwritten immediately

**Cause**: `hasLoadedReadingOrder` flag not working.

**Check**:
1. Look for log: `[SyncStudio useEffect] 🛑 Skipping auto-compute (hasLoadedReadingOrder=true)`
2. If you see `🔄 Computing default order` instead → Flag is not being set
3. Verify line 1632: `setHasLoadedReadingOrder(true);` is being called

### Issue 3: Auto-save not working

**Cause**: `handleDragEnd` not calling save API.

**Check**:
1. Look for log: `[SyncStudio handleDragEnd] 💾 Saving...`
2. If missing → Drag event not firing or `newOrder` is undefined
3. Check for errors in console

### Issue 4: Reading order saves but doesn't load on refresh

**Cause**: Browser cache or code path issue.

**Solution**:
1. Hard refresh (Ctrl+Shift+R)
2. Clear all browser data for localhost
3. Restart Vite dev server
4. Check if alignment array is empty (code path issue)

## Files Modified

### Backend
- `backend/src/routes/audioSyncRoutes.js`
  - Lines 100-187: GET route with reading order loading
  - Lines 555-680: PUT route with reading order saving

### Frontend
- `frontend/src/services/audioSyncService.js`
  - Lines 115-125: `saveSyncStudio` updated to send reading order
  
- `frontend/src/pages/SyncStudio.jsx`
  - Line 204: `hasLoadedReadingOrder` state added
  - Lines 213-269: useEffect with flag to prevent overwriting
  - Lines 271-313: `handleDragEnd` with auto-save
  - Lines 1597-1636: Reading order loading logic

## Next Steps

1. **Do a hard refresh** (Ctrl+Shift+R) - This should fix it!
2. Check browser console for the expected logs
3. If still not working, use the debug tool
4. If debug tool shows reading order in API response but frontend doesn't load it → Code path issue (Step 5)
5. Report back with:
   - What logs you see in browser console
   - What the debug tool shows
   - Any errors in console

## Debug Tool Usage

The debug tool (`frontend/debug-reading-order.html`) provides:

1. **Test GET API** - Directly calls the backend GET endpoint and shows the full response
2. **Test SAVE API** - Saves a test reading order and verifies it was saved
3. **Clear Browser Cache** - Clears service workers and cache storage

**How to use:**
1. Open `http://localhost:5173/debug-reading-order.html` in browser
2. Enter Job ID (default: 184)
3. Click "Test GET API" to see if backend returns reading order
4. If GET works but frontend doesn't load it → Browser cache issue
5. Click "Clear Browser Cache" then do hard refresh

## Success Criteria

✅ After hard refresh, you should see:
1. Console logs showing reading order being loaded
2. Text blocks in the order you saved them
3. After dragging, green "Reading order saved" indicator appears
4. After page refresh, order persists

If all these work → **Reading order persistence is complete!** 🎉
