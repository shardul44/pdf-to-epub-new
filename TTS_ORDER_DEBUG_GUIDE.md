# TTS Audio Order Debugging Guide

## Current Status

I've added comprehensive logging to track the order of text blocks through the entire TTS generation pipeline.

## What Was Changed

### Frontend (`frontend/src/pages/SyncStudio.jsx`)

Added detailed logging in `handleGenerateAudio` function to track:
1. **sortedIds** - The current sidebar order (lines 2180-2182)
2. **filtered elements** - Elements after granularity filtering (line 2182)
3. **orderedElements** - Elements reordered according to sortedIds (lines 2197-2199)
4. **textBlocks** - Final blocks being sent to backend (lines 2227-2229)
5. **segments** - Segments received from backend with timing info (lines 2267-2283)

### Backend (`backend/src/routes/audioSyncRoutes.js`)

Added logging to verify order preservation:
1. **Received text blocks** - Order as received from frontend (lines 941-942)
2. **Chunks after deduplication** - Final order sent to TTS (lines 943-944)

## How to Test

### Step 1: Refresh Browser
**IMPORTANT:** Press `Ctrl+R` or `F5` to reload the page and get the new code with logging.

### Step 2: Open Browser Console
Press `F12` to open Developer Tools and go to the Console tab.

### Step 3: Reorder Items (Optional)
Drag and drop items in the sidebar to create a custom order.

### Step 4: Generate TTS
Click "Generate TTS" button and watch the console logs.

## What to Look For

### Expected Console Output

```
[handleGenerateAudio] 🔍 Using sidebar order (sortedIds) for TTS generation
[handleGenerateAudio] 🔍 sortedIds length: 15
[handleGenerateAudio] 🔍 filtered elements length: 15
[handleGenerateAudio] 🔍 First 5 sortedIds: ["page1_s1", "page1_s2", "page1_s3", "page1_s4", "page1_s5"]
[handleGenerateAudio] 🔍 First 5 filtered IDs: ["page1_s1", "page1_s2", "page1_s3", "page1_s4", "page1_s5"]
[handleGenerateAudio] ✅ Ordered 15 elements according to sidebar order
[handleGenerateAudio] ✅ First 5 ordered IDs: ["page1_s1", "page1_s2", "page1_s3", "page1_s4", "page1_s5"]
[handleGenerateAudio] ✅ Last 5 ordered IDs: ["page1_s11", "page1_s12", "page1_s13", "page1_s14", "page1_s15"]
[handleGenerateAudio] 📤 Sending 15 text blocks to backend in sidebar order
[handleGenerateAudio] 📤 First 5 text block IDs: ["page1_s1", "page1_s2", "page1_s3", "page1_s4", "page1_s5"]
[handleGenerateAudio] 📤 Last 5 text block IDs: ["page1_s11", "page1_s12", "page1_s13", "page1_s14", "page1_s15"]
```

### Backend Logs (in terminal)

```
[Audio Generate] Using 15 provided text blocks (granularity: sentence)
[Audio Generate] 📥 First 5 received IDs: ["page1_s1", "page1_s2", "page1_s3", "page1_s4", "page1_s5"]
[Audio Generate] 📥 Last 5 received IDs: ["page1_s11", "page1_s12", "page1_s13", "page1_s14", "page1_s15"]
[Audio Generate] 🎯 First 5 chunk IDs after dedup: ["page1_s1", "page1_s2", "page1_s3", "page1_s4", "page1_s5"]
[Audio Generate] 🎯 Last 5 chunk IDs after dedup: ["page1_s11", "page1_s12", "page1_s13", "page1_s14", "page1_s15"]
```

### Segments Received

```
[handleGenerateAudio] 📊 Received 15 segments from backend
[handleGenerateAudio] 📊 First segment: {blockId: "page1_s1", startTime: 0, endTime: 2.5, ...}
[handleGenerateAudio] 📊 Last segment: {blockId: "page1_s15", startTime: 35.2, endTime: 38.7, ...}
[handleGenerateAudio] 📊 Segment 0: page1_s1 (0.00s - 2.50s)
[handleGenerateAudio] 📊 Segment 1: page1_s2 (2.50s - 5.10s)
[handleGenerateAudio] 📊 Segment 2: page1_s3 (5.10s - 7.80s)
...
[handleGenerateAudio] 📊 Segment 13: page1_s14 (32.50s - 35.20s)
[handleGenerateAudio] 📊 Segment 14: page1_s15 (35.20s - 38.70s)
```

## Key Points to Verify

1. **Order Consistency**: The IDs should be in the same order throughout:
   - sortedIds → filtered → ordered → textBlocks → received → chunks → segments

2. **Timing Sequence**: Segment timings should be sequential:
   - Segment 0 starts at 0s
   - Each segment's start time = previous segment's end time
   - Last segment has the highest end time

3. **No Duplicates**: Each ID should appear only once

4. **Sidebar Match**: The order in logs should match what you see in the sidebar

## If Audio Still Plays in Wrong Order

If the logs show correct order but audio plays incorrectly, the issue might be:

1. **Browser Cache**: Try hard refresh (`Ctrl+Shift+R`)
2. **Audio File Not Updated**: Check if the audio file timestamp changed
3. **Waveform Not Reloaded**: Check for waveform destruction logs
4. **Region Timing Issue**: Verify segment timings are sequential

## Next Steps

After testing with these logs, share the console output so we can identify exactly where the order is being lost (if at all).
