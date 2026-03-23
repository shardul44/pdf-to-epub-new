# Testing Manual Section Boundary Order Fix

## How to Test

### Step 1: Clear Browser Cache
1. Open DevTools (F12)
2. Right-click the refresh button
3. Select "Empty Cache and Hard Reload"
4. This ensures you're running the latest frontend code

### Step 2: Run Manual Section Boundaries
1. Go to Sync Studio for your job
2. Set manual audio boundaries
3. Click "Run Alignment" with "Manual section boundaries" selected
4. **Watch the backend console logs**

### Step 3: Check Backend Console Logs

You should see logs like this:

```
[SyncStudio align] Manual section boundaries complete: 15 sentences, 0 words
[SyncStudio align] 📋 Found saved reading order for 0 pages
[SyncStudio align] 🔍 Before applyReadingOrder: 15 results
[SyncStudio align] 🔍 First 5 items before reorder: [
  { id: 'chapter1_page1_p1_s1', startTime: '75.15', endTime: '77.08', pageNumber: 1 },
  { id: 'chapter1_page1_p1_s2', startTime: '82.00', endTime: '86.22', pageNumber: 1 },
  { id: 'chapter1_page1_p1_s3', startTime: '77.09', endTime: '82.00', pageNumber: 1 },
  ...
]
[applyReadingOrder] 📊 No saved order for page 1, sorted 15 segments by start time
[SyncStudio align] 🔍 After applyReadingOrder: 15 results
[SyncStudio align] 🔍 First 5 items after reorder: [
  { id: 'chapter1_page1_p1_s1', startTime: '75.15', endTime: '77.08', pageNumber: 1 },
  { id: 'chapter1_page1_p1_s3', startTime: '77.09', endTime: '82.00', pageNumber: 1 },
  { id: 'chapter1_page1_p1_s2', startTime: '82.00', endTime: '86.22', pageNumber: 1 },
  ...
]
[SyncStudio align] 💾 Saving 15 segments to database...
[SyncStudio align] 💾 First 5 segments being saved: [
  { id: 'chapter1_page1_p1_s1', startTime: '75.15', endTime: '77.08', pageNumber: 1 },
  { id: 'chapter1_page1_p1_s3', startTime: '77.09', endTime: '82.00', pageNumber: 1 },
  { id: 'chapter1_page1_p1_s2', startTime: '82.00', endTime: '86.22', pageNumber: 1 },
  ...
]
```

**Key things to check:**
1. **Before reorder:** Items might be in XHTML order (s1, s2, s3)
2. **After reorder:** Items should be in audio timing order (s1, s3, s2)
3. **Being saved:** Should match "After reorder"

### Step 4: Check Frontend Sidebar

After alignment completes:
1. Look at the sidebar on the right
2. Items should be in audio playback order (sorted by start time)
3. The order should match the "After reorder" log

### Step 5: Play Audio

1. Click play on the waveform
2. Audio should play in the same order as shown in sidebar
3. Highlighting should follow the audio

## Expected Behavior

### Your Example:

**XHTML Order:**
```
1. chapter1_page1_p1_s1: "Horses are fast, too."
2. chapter1_page1_p1_s2: "Some horses can run more than 50 miles per hour."
3. chapter1_page1_p1_s3: "People like to watch horse races..."
```

**Audio Timing:**
```
1. chapter1_page1_p1_s1: 1:15.15 - 1:17.08
2. chapter1_page1_p1_s3: 1:17.09 - 1:22.00  ← Plays BEFORE s2
3. chapter1_page1_p1_s2: 1:22.00 - 1:26.22  ← Plays AFTER s3
```

**Expected Sidebar Order (After Fix):**
```
1. chapter1_page1_p1_s1 (1:15.15 - 1:17.08)
2. chapter1_page1_p1_s3 (1:17.09 - 1:22.00)  ← Should be #2
3. chapter1_page1_p1_s2 (1:22.00 - 1:26.22)  ← Should be #3
```

## If Still Not Working

### Check 1: Verify Backend Code Was Saved

Open `backend/src/routes/audioSyncRoutes.js` and check line ~240:

```javascript
} else {
  // No saved order for this page, sort by start time (audio playback order)
  const sortedByTime = pageSegments.sort((a, b) => {
    const startA = Number(a.startTime ?? a.start_time ?? 0);
    const startB = Number(b.startTime ?? b.start_time ?? 0);
    return startA - startB;
  });
  reorderedSegments.push(...sortedByTime);
  totalPages++;
  console.log(`[applyReadingOrder] 📊 No saved order for page ${page}, sorted ${sortedByTime.length} segments by start time`);
}
```

If this code is NOT there, the fix wasn't applied.

### Check 2: Restart Backend Server

1. Stop the backend server (Ctrl+C)
2. Start it again: `npm start` or `node server.js`
3. Try manual section boundaries again

### Check 3: Check Database

If segments are still in wrong order, check the database directly:

```sql
SELECT block_id, start_time, end_time, page_number 
FROM audio_syncs 
WHERE conversion_job_id = YOUR_JOB_ID 
ORDER BY page_number, start_time;
```

This should show segments in audio playback order.

### Check 4: Frontend Cache

The frontend might be caching old data:
1. Open DevTools (F12)
2. Go to Application tab
3. Clear Storage
4. Refresh page (Ctrl+R)

## Debug Information to Share

If it's still not working, please share:

1. **Backend console logs** (the ones starting with `[SyncStudio align]` and `[applyReadingOrder]`)
2. **Screenshot of sidebar** showing the order
3. **Audio timings** for the blocks (hover over them in sidebar to see timing)
4. **Which block is playing first** when you click play

This will help me identify where the issue is occurring.
