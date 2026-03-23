# TTS Reading Order - Complete Test Guide

## Expected Behavior

**Every time you reorder and click "Generate TTS", the audio should be regenerated in the new order.**

## Step-by-Step Test

### Test 1: Initial Generation

1. **Open Sync Studio** for job 184
2. **Navigate to Page 10** (All About Horses)
3. **Note the current order** in the right sidebar
4. **Click "Generate TTS"**
5. **Wait for generation** to complete
6. **Play audio** and note the order
7. **Expected:** Audio plays in the current order

### Test 2: Reorder and Regenerate

1. **Drag the first text block** to the last position
2. **Wait for green indicator:** "Reading order saved"
3. **Open browser console** (F12)
4. **Click "Generate TTS"** again
5. **Watch console logs** for:
   ```
   [handleGenerateAudio] ✅ Applied reading order for page 10: X ordered, Y remaining
   [handleGenerateAudio] 📋 Total elements after applying reading order: X
   [handleGenerateAudio] ✅ TTS generation complete, received X segments
   [handleGenerateAudio] 🔄 Destroying existing waveform to force reload
   [handleGenerateAudio] 🔄 Setting new audio URL with cache-buster
   ```
6. **Wait for generation** to complete
7. **Play audio**
8. **Expected:** Audio plays in NEW order (first item now plays last)

### Test 3: Multiple Regenerations

1. **Change order again** (drag different items)
2. **Click "Generate TTS"**
3. **Wait and play**
4. **Expected:** Audio respects new order
5. **Repeat 2-3 times** with different orders
6. **Expected:** Each time, audio respects current order

## Console Logs to Verify

### When you drag to reorder:
```
[SyncStudio handleDragEnd] 📦 New order for page 10: [array]
[SyncStudio handleDragEnd] 🔒 Set hasManualOrder=true for page 10
[SyncStudio handleDragEnd] 💾 Saving X segments and Y reading order items for page 10
[SyncStudio handleDragEnd] ✅ Auto-saved reading order for page 10
```

### When you click "Generate TTS":
```
[handleGenerateAudio] ✅ Applied reading order for page 10: 42 ordered, 0 remaining
[handleGenerateAudio] 📋 Total elements after applying reading order: 42
[handleGenerateAudio] ✅ TTS generation complete, received 42 segments
[handleGenerateAudio] 🔄 Destroying existing waveform to force reload
[handleGenerateAudio] 🔄 Setting new audio URL with cache-buster: http://...?t=...&regenerated=true
```

### Backend logs (in terminal):
```
[Audio Generate] Using 42 provided text blocks (granularity: sentence)
[Audio] Path: Google Cloud TTS (per-section), 42 blocks
```

## Troubleshooting

### Issue 1: Audio doesn't change after regeneration

**Symptoms:**
- You reorder items
- Click "Generate TTS"
- Audio still plays in old order

**Check:**
1. Open browser console (F12)
2. Look for: `[handleGenerateAudio] ✅ Applied reading order for page 10`
3. If you DON'T see this log:
   - **Problem:** Reading order not being applied
   - **Solution:** Refresh browser (Ctrl+R)

4. If you DO see the log but audio is still wrong:
   - **Problem:** Browser cache or waveform not reloading
   - **Solution:** Hard refresh (Ctrl+Shift+R)

### Issue 2: "Generate TTS" button doesn't work

**Symptoms:**
- Button is disabled or nothing happens

**Check:**
1. Is `pdfId` available? (Check console for errors)
2. Is button disabled? (Should only be disabled during generation)
3. Try refreshing the page

### Issue 3: Reading order not saving

**Symptoms:**
- You drag items but no green indicator appears
- Console shows no save logs

**Check:**
1. Look for: `[SyncStudio handleDragEnd] ✅ Auto-saved reading order`
2. If missing:
   - **Problem:** Drag handler not working
   - **Solution:** Refresh browser

### Issue 4: Backend generates wrong order

**Symptoms:**
- Frontend logs show correct order
- But backend generates in wrong order

**Check backend terminal:**
1. Look for: `[Audio Generate] Using X provided text blocks`
2. The text blocks should be in the order you set
3. If they're in wrong order:
   - **Problem:** Frontend sending wrong order
   - **Solution:** Check frontend logs for the actual order being sent

## What Should Happen (Complete Flow)

### 1. User Drags Item
```
Frontend: Drag detected
Frontend: Update sortedIds state
Frontend: Update readingOrderByPage state
Frontend: Call saveSyncStudio API
Backend: Save to database
Frontend: Show green indicator
```

### 2. User Clicks "Generate TTS"
```
Frontend: Load readingOrderByPage from state
Frontend: Apply reading order to parsedElements
Frontend: Create ordered textBlocks array
Frontend: Send textBlocks to backend
Backend: Receive textBlocks in custom order
Backend: Generate audio in that order
Backend: Return segments
Frontend: Wait 500ms
Frontend: Destroy old waveform
Frontend: Set new audio URL with cache-buster
Frontend: Waveform reloads with new audio
```

### 3. User Plays Audio
```
Waveform: Load audio from new URL
Browser: Fetch audio file (cache-busted)
Audio: Plays in custom order ✅
```

## Success Criteria

After following this guide:
- ✅ Drag and drop saves reading order
- ✅ Green indicator appears after drag
- ✅ Console logs show order being applied
- ✅ TTS generates in custom order
- ✅ Audio plays in custom order
- ✅ Multiple regenerations work
- ✅ Each regeneration respects current order

## Quick Test Commands

### In Browser Console:
```javascript
// Check if reading order is saved
console.log('Reading order by page:', readingOrderByPage);

// Check current page
console.log('Current page:', currentPageNumber);

// Check sorted IDs (current order in sidebar)
console.log('Sorted IDs:', sortedIds);
```

## If Nothing Works

1. **Restart backend server:**
   ```bash
   cd backend
   npm start
   ```

2. **Hard refresh browser:**
   - Ctrl+Shift+R (Windows/Linux)
   - Cmd+Shift+R (Mac)

3. **Clear browser cache:**
   - F12 → Application → Clear storage → Clear site data

4. **Check both consoles:**
   - Browser console (F12)
   - Backend terminal

5. **Share logs:**
   - Copy browser console logs
   - Copy backend terminal logs
   - Share what you see vs what you expect

## Expected Result

**Every time you:**
1. Reorder items (drag and drop)
2. Click "Generate TTS"
3. Wait for completion
4. Play audio

**The audio should play in the order you just set!** 🎉

If this is NOT happening, please share:
- What you see in browser console
- What you see in backend terminal
- What order you set
- What order the audio plays in
