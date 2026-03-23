# Audio File Path Comparison: Run Alignment vs Manual Tap-to-Sync

This document compares how audio file paths are handled from execution to EPUB download for:
1. **Run Alignment (Auto-sync)** - `/api/audio-sync/sync-studio/:jobId/align`
2. **Manual Tap-to-Sync** - Frontend manual sync + Save

---

## 1. Run Alignment (Auto-sync) Flow

### Step 1: Audio Resolution
**Location:** `backend/src/routes/audioSyncRoutes.js` - `POST /api/audio-sync/sync-studio/:jobId/align`

```javascript
const resolvedAudioPath = await resolveJobAudioPath(jobId);
```

**`resolveJobAudioPath()` priority order:**
1. `uploads/audio/uploaded_audio_<jobId>.mp3` (uploaded audio - highest priority)
2. Path from existing sync record (`audio_file_path` in database)
3. `tts_output/combined_audio_<jobId>.mp3` (TTS-generated)

**Example resolved path:**
- Absolute: `D:\uploads\audio\uploaded_audio_183.mp3`
- Or: `D:\tts_output\combined_audio_183.mp3`

---

### Step 2: Store Audio Path in Database
**Location:** `backend/src/routes/audioSyncRoutes.js` lines 449-451

```javascript
const normalizedPath = path.relative(getUploadDir(), resolvedAudioPath).replace(/\\/g, '/');
const audioFilePath = normalizedPath.startsWith('audio') 
  ? normalizedPath 
  : path.join('audio', path.basename(resolvedAudioPath)).replace(/\\/g, '/');
```

**Path normalization logic:**
- If `resolvedAudioPath` = `D:\uploads\audio\uploaded_audio_183.mp3`
- `normalizedPath` = `audio/uploaded_audio_183.mp3` (relative to uploads dir)
- `audioFilePath` stored in DB = `audio/uploaded_audio_183.mp3`

**Database storage:**
```javascript
await AudioSyncModel.create({
  ...
  audioFilePath: 'audio/uploaded_audio_183.mp3',  // ← Stored as relative path
  ...
});
```

**Result:** All sync records created by Run Alignment have `audio_file_path = 'audio/uploaded_audio_183.mp3'` (or `audio/combined_audio_183.mp3` for TTS)

---

### Step 3: Save & Export (if user clicks Save)
**Location:** `backend/src/routes/audioSyncRoutes.js` - `PUT /api/audio-sync/sync-studio/:jobId`

```javascript
const existingSyncs = await AudioSyncModel.findByJobId(jobId);
const firstAudioPath = existingSyncs[0]?.audio_file_path || null;  // ← Reuses existing path
```

**Behavior:** Uses `firstAudioPath` from existing syncs (already set by Run Alignment)

**Result:** Audio path remains `audio/uploaded_audio_183.mp3` (unchanged)

---

### Step 4: EPUB Generation
**Location:** `backend/src/services/conversionService.js` - `generateReflowableEpub()` lines 2167-2191

```javascript
const syncAudioPath = firstSync.audioFilePath || firstSync.audio_file_path;
// syncAudioPath = 'audio/uploaded_audio_183.mp3'

if (!path.isAbsolute(syncAudioPath)) {
  if (syncAudioPath.startsWith('audio/')) {
    const uploadDir = getUploadDir();
    const audioFileNameOnly = path.basename(syncAudioPath);
    actualAudioFilePath = path.join(uploadDir, 'audio', audioFileNameOnly);
    // actualAudioFilePath = 'D:\uploads\audio\uploaded_audio_183.mp3'
  }
}
```

**EPUB copy:**
```javascript
const audioBuffer = await fs.readFile(audioFilePath);
zip.file(`OEBPS/audio/${audioFileName}`, audioBuffer);
// EPUB contains: OEBPS/audio/uploaded_audio_183.mp3
```

**SMIL file reference:**
```xml
<audio src="audio/uploaded_audio_183.mp3" clipBegin="0:00:00.000" clipEnd="0:00:05.123"/>
```

---

## 2. Manual Tap-to-Sync Flow

### Step 1: Manual Sync (Frontend Only)
**Location:** `frontend/src/pages/SyncStudio.jsx` - `updateSentenceWithWords()` lines 505-589

```javascript
updateSentenceWithWords(sentenceId, snappedStart, snappedEnd, element.text, granularity === 'word');
```

**Behavior:** Only updates frontend state (`syncData`). **No database write yet.**

**Audio used:** Whatever is currently loaded in WaveSurfer (`audioUrl` state)

---

### Step 2: Save & Export
**Location:** `frontend/src/pages/SyncStudio.jsx` - `handleSaveAndExport()` line 3678

```javascript
await audioSyncService.saveSyncStudio(parseInt(jobId), segments);
```

**Backend handler:** `backend/src/routes/audioSyncRoutes.js` - `PUT /api/audio-sync/sync-studio/:jobId` lines 499-521

```javascript
const existingSyncs = await AudioSyncModel.findByJobId(jobId);
const firstAudioPath = existingSyncs[0]?.audio_file_path || null;  // ← PROBLEM: May be null!

for (const block of syncBlocks) {
  const syncData = {
    ...
    audioFilePath: firstAudioPath,  // ← Uses existing path or null
    ...
  };
}
```

**Critical Issue:**
- If no existing syncs exist (user did manual sync without running alignment first), `firstAudioPath = null`
- New sync records are created with `audio_file_path = null` or empty string
- This breaks EPUB generation

---

### Step 3: EPUB Generation
**Location:** `backend/src/services/conversionService.js` - `generateReflowableEpub()` lines 2167-2191

```javascript
const syncAudioPath = firstSync.audioFilePath || firstSync.audio_file_path;
// If manual sync only: syncAudioPath = null or ''

if (!syncAudioPath) {
  // Falls back to checking standard locations
  const possibleAudioFiles = [
    path.join(htmlIntermediateDir, '..', 'uploads', 'tts_audio', `combined_audio_${jobId}.mp3`),
    ...
  ];
}
```

**Problem:** If `audio_file_path` is null, EPUB generation must guess the audio file location, which may fail or use wrong file.

---

## 3. Key Differences

| Aspect | Run Alignment | Manual Tap-to-Sync |
|--------|--------------|-------------------|
| **Audio Resolution** | Uses `resolveJobAudioPath()` (prioritizes uploaded) | Uses whatever is in WaveSurfer (may be TTS) |
| **Path Storage** | Explicitly calculates and stores `audio/uploaded_audio_<jobId>.mp3` | Reuses `firstAudioPath` from existing syncs (may be null) |
| **Database Path** | Always set: `audio/uploaded_audio_<jobId>.mp3` or `audio/combined_audio_<jobId>.mp3` | May be null if no existing syncs |
| **EPUB Generation** | Reads path from DB, resolves to absolute path, copies file | May fail or guess location if path is null |
| **SMIL Reference** | `audio/uploaded_audio_<jobId>.mp3` | May be wrong filename if path was null |

---

## 4. Issues Identified

### Issue 1: Manual Tap-to-Sync doesn't set audio path
**Problem:** When user does manual sync without running alignment first, `firstAudioPath` is null, causing syncs to be saved without `audio_file_path`.

**Fix needed:** In `PUT /api/audio-sync/sync-studio/:jobId`, if `firstAudioPath` is null, resolve it using `resolveJobAudioPath()`:

```javascript
let firstAudioPath = existingSyncs[0]?.audio_file_path || null;
if (!firstAudioPath) {
  // Resolve audio path if not in existing syncs
  const resolvedPath = await resolveJobAudioPath(jobId);
  if (resolvedPath) {
    const normalizedPath = path.relative(getUploadDir(), resolvedPath).replace(/\\/g, '/');
    firstAudioPath = normalizedPath.startsWith('audio') 
      ? normalizedPath 
      : path.join('audio', path.basename(resolvedPath)).replace(/\\/g, '/');
  }
}
```

### Issue 2: Manual Tap-to-Sync may use TTS audio
**Problem:** If user generates TTS, then does manual sync, the syncs will reference TTS audio path, not uploaded audio.

**Current behavior:** Manual sync uses whatever `audioUrl` is loaded (may be TTS).

**Expected behavior:** Manual Tap-to-Sync should always use uploaded audio (if available), matching the fix we just implemented for starting Tap-to-Sync.

**Fix:** Already implemented in `toggleRecording()` - switches to uploaded audio when starting Tap-to-Sync. But we should also ensure `saveSyncStudio` resolves to uploaded audio.

---

## 5. Recommended Fixes

### Fix 1: Ensure Manual Sync uses uploaded audio path
**File:** `backend/src/routes/audioSyncRoutes.js` - `PUT /api/audio-sync/sync-studio/:jobId`

```javascript
// Before line 500
const existingSyncs = await AudioSyncModel.findByJobId(jobId);
let firstAudioPath = existingSyncs[0]?.audio_file_path || null;

// If no existing syncs or path is null, resolve audio path
if (!firstAudioPath) {
  const resolvedPath = await resolveJobAudioPath(jobId);
  if (resolvedPath) {
    const normalizedPath = path.relative(getUploadDir(), resolvedPath).replace(/\\/g, '/');
    firstAudioPath = normalizedPath.startsWith('audio') 
      ? normalizedPath 
      : path.join('audio', path.basename(resolvedPath)).replace(/\\/g, '/');
    console.log(`[SyncStudio save] Resolved audio path: ${firstAudioPath}`);
  } else {
    return badRequestResponse(res, 'No audio file found. Upload or generate audio first.');
  }
}
```

### Fix 2: Verify EPUB generation handles null paths gracefully
**File:** `backend/src/services/conversionService.js` - `generateReflowableEpub()`

Already handles null paths by falling back to standard locations, but should log a warning if path is missing.

---

## 6. Summary

**Run Alignment:**
- ✅ Always resolves audio path explicitly
- ✅ Always stores path in database
- ✅ EPUB generation works reliably

**Manual Tap-to-Sync:**
- ⚠️ Relies on existing syncs for audio path (may be null)
- ⚠️ May use TTS audio instead of uploaded audio
- ⚠️ EPUB generation may fail or use wrong file if path is null

**Solution:** Ensure `saveSyncStudio` endpoint resolves audio path using `resolveJobAudioPath()` when `firstAudioPath` is null, matching Run Alignment behavior.
