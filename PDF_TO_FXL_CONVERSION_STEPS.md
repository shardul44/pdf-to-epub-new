# PDF to FXL (Fixed Layout EPUB) Conversion: Complete Step-by-Step Guide

## Overview
The PDF to FXL conversion is a sophisticated 3-phase automated pipeline that transforms a static PDF into an interactive, audio-synchronized Fixed Layout EPUB 3 document. The system is designed to preserve the exact visual layout of the PDF while adding intelligent text recognition, audio synchronization, and interactive highlighting.

---

## Phase 1: High-Fidelity Normalization (PDF → WebP Images)

### Purpose
Convert PDF pages into high-resolution, standardized image assets that serve as the visual foundation of the FXL EPUB.

### Steps

#### 1.1 PDF Rendering
- **Input**: PDF file path
- **Process**: 
  - Extract total page count from PDF metadata
  - Render each PDF page at **300 DPI** (high fidelity)
  - Output format: PNG images (temporary)
- **Output**: One PNG per page
- **Why 300 DPI?** Ensures crisp, readable text and images when displayed on modern e-readers

#### 1.2 WebP Conversion & Optimization
- **Input**: PNG images from step 1.1
- **Process**:
  - Convert each PNG to WebP format (modern, efficient image codec)
  - Quality setting: 90% (balances file size vs. visual fidelity)
  - Lossless: false (allows slight compression for smaller files)
  - Retry logic: Handles Windows file-lock issues with exponential backoff
- **Output**: WebP files stored in `kitaboo_{jobId}/webp/` directory
- **Why WebP?** 
  - 25-35% smaller than PNG
  - Better compression than JPEG
  - Supported by modern EPUB readers

#### 1.3 Cache Validation
- **Check**: Does a WebP cache already exist for this PDF?
- **If yes**: Skip Phase 1 entirely (reuse existing WebP assets)
- **If no**: Proceed with rendering
- **Benefit**: Dramatically speeds up re-processing the same PDF

#### 1.4 Metadata Extraction
- **For each WebP**: Extract dimensions (width × height in pixels)
- **Store**: Dimensions used later for zone positioning and SMIL generation
- **Example**: A page might be 1200px × 1600px at 300 DPI

---

## Phase 2: Automated Zoning via AI (Image Analysis)

### Purpose
Identify and extract precise bounding boxes for all text, images, and interactive elements on each page.

### Steps

#### 2.1 Zone Detection (Gemini Vision AI)
- **Input**: WebP image + page context
- **Process**:
  - Send WebP to Google Gemini Vision API
  - AI analyzes the image to identify:
    - **Text zones**: Paragraphs, headings, captions
    - **Image zones**: Embedded graphics, photos
    - **Button zones**: Interactive elements (if applicable)
  - For each zone, AI returns:
    - **ID**: Unique identifier (e.g., `p1_z1`)
    - **Type**: 'text', 'image', 'button'
    - **Content**: Extracted text (for text zones)
    - **Bounding box**: `{x, y, w, h}` in pixels
    - **Reading order**: Sequence for text-to-speech
- **Output**: Array of zone objects per page

#### 2.2 Zone Normalization
- **Process**:
  - Normalize zone IDs to be globally unique: `p{pageNumber}_z{index}`
  - Sort zones by reading order (top-to-bottom, left-to-right)
  - Preserve any existing suffix (e.g., `_s0` for sentence, `_w0` for word)
- **Example**: 
  - Before: `zone_1`, `zone_2`
  - After: `p1_z1`, `p1_z2` (page 1, zones 1-2)

#### 2.3 Database Persistence
- **Store**: All zones in `KitabooZone` database table
- **Key**: `(jobId, pdfId, pageNumber)`
- **Benefit**: Zones can be edited in the Zoning Studio and reused

#### 2.4 User Manual Adjustment (Optional)
- **UI**: Zoning Studio (web interface)
- **Capabilities**:
  - View AI-detected zones overlaid on page image
  - Manually adjust zone boundaries (drag/resize)
  - Merge/split zones
  - Change zone type or reading order
  - Save adjustments back to database
- **Benefit**: Corrects AI errors before proceeding to Phase 3

---

## Phase 3: Assembly & Synchronization (EPUB Generation)

### Purpose
Generate the final EPUB 3 package with XHTML, SMIL timing files, CSS styling, and audio synchronization.

### Steps

#### 3.1 Sync Level Selection
- **Options**:
  - **Word-level**: Highlight individual words as they're spoken
  - **Sentence-level**: Highlight entire sentences
- **Impact**: Determines granularity of zone splitting in next step

#### 3.2 Zone Splitting by Sync Level

##### 3.2.1 Word-Level Splitting
- **Input**: Text zones from Phase 2
- **Process**:
  - Split each zone's text into individual words
  - Calculate proportional width for each word based on character count
  - Create sub-zones: `{zoneId}_w0`, `{zoneId}_w1`, etc.
  - **Multi-line fragmentation** (Kitaboo Secret):
    - If text wraps across multiple lines, create line-level fragments
    - Each fragment: `{zoneId}_frag{lineIndex}`
    - Shrink-wrap width to actual text content (not full zone width)
    - Prevents large empty highlight boxes
- **Output**: Word-level zones with precise positioning

##### 3.2.2 Sentence-Level Splitting
- **Input**: Text zones from Phase 2
- **Process**:
  - Split text by sentence boundaries (`.`, `!`, `?`)
  - Fallback: Split by semicolons (for image credits, etc.)
  - Fallback: Split by newlines
  - Create sub-zones: `{zoneId}_s0`, `{zoneId}_s1`, etc.
  - Apply multi-line fragmentation for wrapped sentences
  - Each line fragment: `{zoneId}_s{sentIdx}_frag{lineIdx}`
- **Output**: Sentence-level zones with line fragments

#### 3.3 XHTML Generation

##### 3.3.1 Page Structure
- **For each page**:
  - Create XHTML file: `page_{pageNum}.xhtml`
  - Set viewport dimensions to match WebP (e.g., 1200×1600)
  - Embed WebP as background image (full-page)

##### 3.3.2 Overlay Text Layer
- **For each zone**:
  - Create `<span>` elements with:
    - **ID**: Zone ID (e.g., `p1_z1_w0`)
    - **Class**: `smil-target` (for SMIL linking)
    - **Style**: Absolute positioning to match zone coordinates
      - `position: absolute`
      - `top: {y}px; left: {x}px`
      - `width: {w}px; height: {h}px`
    - **Content**: Zone text (transparent, so original PDF text shows through)
  - For line fragments: Add class `kitaboo-atomic-wrap`
  - Set `color: transparent` so only the background image is visible

##### 3.3.3 CSS Styling
- **Highlight effect**:
  - Active highlight: `#FFF59D` (light yellow)
  - Blend mode: `mix-blend-mode: multiply`
  - Effect: "Stains" the background image with color while preserving details
- **Pseudo-class**: `-epub-media-overlay-active`
  - Applied when SMIL triggers this element during audio playback

#### 3.4 Audio Synthesis (TTS)

##### 3.4.1 Text-to-Speech Generation
- **Input**: All text zones in reading order
- **Service**: Google Cloud Text-to-Speech
- **Settings**:
  - Language: English (or configured language)
  - Voice: Natural-sounding neural voice
  - **enableTimePointing: 'WORD'** (critical)
    - Returns millisecond-accurate start/end time for every word
- **Output**: 
  - Audio file: `narration.mp3` (or WAV for processing)
  - Word-level timings: `[{word, startTime, endTime}, ...]`

##### 3.4.2 Audio Normalization (CBR)
- **Process**:
  - Convert VBR (Variable Bit Rate) audio to CBR (Constant Bit Rate)
  - Resample to 16 kHz (standard for EPUB readers)
  - Format: WAV (for alignment processing)
- **Why?** Fixes HTML5 audio duration drift and ensures accurate SMIL timing

##### 3.4.3 Alignment & Refinement (Aeneas Service)

###### 3.4.3.1 Global Alignment
- **Input**: Full narration audio + all book text (combined segments)
- **Process**:
  - Run Aeneas alignment algorithm ONCE on entire audio
  - Settings:
    - `aba_no_zero: true` (avoid ghost segments)
    - `aba_percent_value: 0.5` (50% threshold for segment matching)
  - Output: Precise start/end timestamps for each text segment
- **Why global?** Prevents "duration stretching" (highlights filling entire audio)

###### 3.4.3.2 Silence Snapping
- **Input**: Alignment results + full narration audio
- **Process**:
  - Detect silence periods in audio (-35dB threshold)
  - For each segment end: Snap to start of next silence
  - Effect: Highlights end naturally when speaker pauses
- **Benefit**: Prevents highlights cutting mid-breath

###### 3.4.3.3 Weighted Word Propagation
- **Process**:
  - For short words: Apply minimum duration (e.g., 100ms)
  - Add padding around punctuation
  - Weight character counts for proportional timing
- **Benefit**: Ensures short words are visible long enough to read

#### 3.5 SMIL Generation (Synchronization)

##### 3.5.1 SMIL File Structure
- **For each page**: Create `page_{pageNum}.smil`
- **Format**: XML-based synchronization markup
- **Structure**:
  ```xml
  <smil>
    <body>
      <par id="p1_s1" begin="0.5s" end="2.3s">
        <audio src="narration.mp3" clipBegin="0.5s" clipEnd="2.3s"/>
        <text src="page_1.xhtml#p1_z1_s0_frag0"/>
        <text src="page_1.xhtml#p1_z1_s0_frag1"/>
      </par>
    </body>
  </smil>
  ```

##### 3.5.2 Timing Mapping
- **For each sentence/word**:
  - Get start time from audio alignment
  - Get end time from audio alignment
  - Create `<par>` (parallel) element with:
    - `begin`: Start time (e.g., "0.5s")
    - `end`: End time (e.g., "2.3s")
    - Audio clip: `clipBegin` and `clipEnd` (same times)
    - Text references: All zone IDs for this segment (including line fragments)
- **Multi-zone linking**: One SMIL entry can link multiple zone IDs
  - Example: Sentence split into 3 line fragments → all 3 light up simultaneously

##### 3.5.3 Page-Level Distribution
- **Process**:
  - Filter global alignment results by page number
  - Generate one SMIL per page with page-specific zone IDs
  - All pages share same `narration.mp3` (offset secret)
- **Benefit**: Modular EPUB structure; each page is self-contained

#### 3.6 EPUB Package Assembly

##### 3.6.1 Directory Structure
```
EPUB/
├── META-INF/
│   └── container.xml          (EPUB manifest)
├── OEBPS/
│   ├── content.opf            (Package document)
│   ├── toc.ncx                (Navigation)
│   ├── page_1.xhtml           (Page 1 content)
│   ├── page_2.xhtml           (Page 2 content)
│   ├── page_1.smil            (Page 1 sync)
│   ├── page_2.smil            (Page 2 sync)
│   ├── narration.mp3          (Audio)
│   ├── styles.css             (Styling)
│   └── images/
│       ├── page_1.webp        (Page 1 background)
│       └── page_2.webp        (Page 2 background)
└── mimetype                   (EPUB signature)
```

##### 3.6.2 Manifest Generation
- **content.opf**: Lists all resources
  - XHTML files
  - SMIL files
  - Audio file
  - WebP images
  - CSS stylesheet
  - Metadata (title, author, language, etc.)

##### 3.6.3 Navigation
- **toc.ncx**: Table of contents
  - Chapter/page structure
  - Navigation points for e-reader UI

##### 3.6.4 ZIP Packaging
- **Process**:
  - Compress all files into ZIP archive
  - Rename to `.epub` extension
  - Add `mimetype` file as first entry (uncompressed)
- **Output**: `{jobId}.epub` file

#### 3.7 Database Finalization
- **Update conversion job**:
  - Status: `COMPLETED`
  - Progress: 100%
  - EPUB file path: `/epub_output/{jobId}.epub`
  - Completion timestamp
- **Store**: EPUB metadata for later retrieval

---

## Key Architectural Concepts

### 1. The "Kitaboo Secret": Multi-Line Fragmentation
- **Problem**: Traditional highlighting creates large rectangular blocks over paragraphs
- **Solution**: Split sentences into line-level fragments with shrink-wrapped widths
- **Result**: Highlights "hug" the text exactly, looking professional and precise

### 2. Global Alignment Strategy
- **Why not page-by-page?** Would cause "duration stretching" (highlights filling entire audio)
- **Solution**: Run Aeneas ONCE on full audio + all text; map results back to pages by zone ID
- **Benefit**: Accurate, natural-sounding synchronization across entire book

### 3. Audio-Page Association
- **Offset Secret**: All pages share the same `narration.mp3` file
- **Mechanism**: SMIL `clipBegin` and `clipEnd` specify which portion of audio plays for each page
- **Benefit**: Single audio file for entire book; SMIL handles page-specific timing

### 4. Transparent Overlay Text
- **Why transparent?** Preserves high-quality text from original PDF image
- **Benefit**: Readers see crisp, original text instead of lower-quality digital font
- **Highlight**: Multiply blend mode "stains" background while keeping text visible

---

## Error Handling & Fallbacks

### Phase 1 Failures
- **WebP conversion fails**: Retry with exponential backoff (0ms, 400ms, 800ms, 1500ms)
- **File lock (Windows)**: Copy to temp file, then rename
- **Out of memory**: Process pages in batches

### Phase 2 Failures
- **Gemini API timeout (3 min)**: Fall back to proportional zone splitting
- **AI detection fails**: Use deterministic proportional splitting
- **No zones detected**: Create default full-page zone

### Phase 3 Failures
- **TTS synthesis fails**: Skip audio; generate text-only EPUB
- **Aeneas alignment fails**: Use proportional timing
- **SMIL generation fails**: Create basic SMIL without silence snapping

---

## Performance Optimizations

### 1. Caching
- **WebP cache**: Skip Phase 1 if cache exists and page count matches
- **Zone cache**: Reuse zones from database if available
- **Audio cache**: Store TTS results for identical text

### 2. Concurrency Control
- **Max concurrent jobs**: 2 (configurable via `MAX_CONCURRENT_JOBS`)
- **Rate limiting**: Automatic Gemini API rate limit handling
- **Queue system**: Waiting jobs processed in FIFO order

### 3. Batch Processing
- **Image rendering**: Process multiple pages in parallel
- **Zone detection**: Batch Gemini API calls where possible
- **SMIL generation**: Generate all SMIL files in parallel

---

## Configuration & Environment Variables

```env
# Phase 1: PDF Rendering
PDF_RENDER_DPI=300                    # Resolution for PDF rendering

# Phase 2: AI Zoning
GEMINI_API_KEY=...                    # Google Gemini API key
AI_TIMEOUT_MS=180000                  # 3 minutes

# Phase 3: Audio & Sync
TTS_LANGUAGE=en-US                    # Text-to-speech language
TTS_VOICE=neural                      # Voice type
AENEAS_TIMEOUT=300                    # Alignment timeout (seconds)

# Job Management
MAX_CONCURRENT_JOBS=2                 # Max parallel conversions
```

---

## Summary

The PDF to FXL conversion is a sophisticated pipeline that:

1. **Normalizes** PDF pages into high-resolution WebP images
2. **Analyzes** images with AI to extract text zones and coordinates
3. **Generates** XHTML with transparent overlay text and precise positioning
4. **Synthesizes** audio and aligns it to text with millisecond accuracy
5. **Creates** SMIL files linking audio timestamps to text elements
6. **Packages** everything into a standards-compliant EPUB 3 file

The result is an interactive, audio-synchronized, visually faithful digital book that preserves the original PDF layout while adding intelligent text recognition and professional highlighting.
