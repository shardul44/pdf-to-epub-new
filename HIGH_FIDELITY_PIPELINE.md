# High-Fidelity PDF to EPUB Pipeline

This document describes the new 3-Phase High-Fidelity pipeline implemented using **PyMuPDF**, **Poppler**, and **OpenCV**.

## Overview

The new pipeline (`KitabooFxlService.processPdfHighFidelity`) provides pixel-perfect rendering and coordinate extraction for Fixed-Layout EPUBs.

### Phase 1: Rendering & Background Preparation
- **Tool**: PyMuPDF (faster and often better than Poppler, though Poppler logic is similar).
- **Process**: Renders PDF pages to high-resolution PNGs (300 DPI).
- **Output**: `high_fidelity_render/page_N.png`

### Phase 2: Coordinate Extraction & Text Removal
- **Tool**: PyMuPDF (fitz) for coordinates, OpenCV for cleanup.
- **Process**:
    1.  Extracts exact bounding boxes for every word/span.
    2.  Uses **Inpainting** (OpenCV) to remove the text from the background image, preventing "ghosting" when the real text is overlaid in the EPUB.
- **Output**: `coords.json` and `page_N_clean.png`

### Phase 3: Reconstructing FXL HTML
- **Tool**: KitabooFxlService
- **Process**: Maps the extracted coordinates and cleaned images into a structured page object compatible with the EPUB generator.

## Prerequisites

To use this pipeline, install the new Python dependencies:

```bash
cd backend
pip install -r requirements-kitaboo.txt
```

This installs:
- `pymupdf` (for rendering and extraction)
- `opencv-python` (for image cleanup)
- `pillow` (image processing)

## Usage

You can invoke the pipeline via `KitabooFxlService`:

```javascript
import { KitabooFxlService } from './src/services/KitabooFxlService.js';

const result = await KitabooFxlService.processPdfHighFidelity(
  'job_123', 
  '/path/to/book.pdf', 
  'pdf_1', 
  (progress, step) => console.log(`${progress}% - ${step}`)
);

console.log(result.pages); 
// Contains: { pageNumber, imagePath, zones: [{ content, x, y, w, h }] }
```
