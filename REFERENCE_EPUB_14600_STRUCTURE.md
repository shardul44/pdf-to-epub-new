# Reference EPUB (14600) — Structure for FXL Match

This document describes how the reference EPUB (14600.epub) is built so our classic FXL pipeline can follow the same approach.

## Package layout

- **mimetype** (first file, uncompressed)
- **META-INF/container.xml** → rootfile `OPS/content.opf`
- **OPS/** = content root (not `EPUB/`)

## Naming conventions

| Asset        | Pattern              | Example            |
|-------------|----------------------|--------------------|
| Page XHTML  | `page-NNNN.xhtml`    | page-0001.xhtml    |
| Page CSS    | `page-NNNN.css`      | page-0001.css      |
| SMIL        | `smil/page-NNNN.smil`| smil/page-0001.smil|
| Audio       | `audio/page-NNNN.mp3`| audio/page-0001.mp3|
| Background  | `images/bgN.jpg`      | images/bg1.jpg     |

All page numbers are **4-digit zero-padded** (0001, 0002, …).

## content.opf

- **Metadata**: `fixed-layout`, `pre-paginated`, `rendition:spread` (e.g. landscape), `media:active-class` = `-epub-media-overlay-active`, `media:duration` refines per SMIL item.
- **Manifest**: One item per: xhtml, **per-page css** (page-0001_ccs → page-0001.css), smil (smil/page-0001.smil), audio (audio/page-0001.mp3), images (images/bgN.jpg).
- **Spine**: cover, blank, then page-0001, page-0002, … with `properties="page-spread-left"` or `page-spread-right`.
- **XHTML items**: `media-overlay="page-0001_smil"` when the page has SMIL.

## XHTML page structure

```html
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en-US" xmlns:epub="http://www.idpf.org/2007/ops">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=577, height=852" />
    <link rel="stylesheet" type="text/css" href="default.css" />
    <link rel="stylesheet" type="text/css" href="style.css" />
    <link rel="stylesheet" type="text/css" href="page-0001.css" />
    <title>…</title>
  </head>
  <body epub:type="bodymatter">
    <section>
      <span id="pg_1" title="1" style="display: none"></span>
      <div id="page-container">
        <div id="pf1" class="pf w0 h0" data-page-no="1">
          <div class="pc pc1 w0 h0">
            <img class="bi w0 h0" alt="" src="images/bg1.jpg" />
            <!-- Text fragments: each with id for SMIL and/or positioning -->
            <div class="t ..." id="t1_2">...</div>
            <div class="t ..." id="t2_2">...</div>
          </div>
          <div class="pi" data-data='{"ctm":[1.78,0,0,1.78,0,0]}'></div>
        </div>
      </div>
    </section>
  </body>
</html>
```

- **viewport**: page width and height in px.
- **CSS**: `default.css` (layout: #page-container, .pf, .pc, .bi, .t), `style.css` (optional shared), **page-NNNN.css** (per-fragment positioning and font/size).
- **Body**: `epub:type="bodymatter"`.
- **Structure**: `section` → hidden `span#pg_N` → `#page-container` → `#pfN.pf.w0.h0` → `.pc.pcN.w0.h0` → `img.bi` (background) → text divs.
- **Text divs**: `class="t ..."` and unique `id` (e.g. t1_2, t2_2). SMIL targets can be on the same element or on inner `<span id="SML0">`.

## Page CSS (page-NNNN.css)

- **Base for .t**: `position: absolute; white-space: pre;` (and in reference, transform scale 0.25).
- **Positioning**: by **ID** in the page-specific CSS:
  - `#t1_2{left:148px;top:770px;}`
  - `#t2_2{left:275px;top:248px;}`
  - Optional: letter-spacing, word-spacing.
- **Font/size**: classes like `.s1_2{ FONT-SIZE: 110px; FONT-FAMILY: ... }` (or shared in style.css).

So the reference uses **one CSS file per page** and **ID-based** left/top in that file, not only shared coordinate classes.

## SMIL (smil/page-NNNN.smil)

- Namespace: `http://www.w3.org/ns/SMIL` version 3.0.
- No `<head>`; body only with `<par>` elements.
- **Paths**: From `smil/`, XHTML is `../page-0001.xhtml`, audio is `../audio/page-0001.mp3`.
- **Format**:
  - `<par id="par1"><text src="../page-0001.xhtml#SML0"/><audio src="../audio/page-0001.mp3" clipBegin="0.000000s" clipEnd="1.300673s"/></par>`
- **Targets**: Element IDs in the XHTML (e.g. SML0, SML1 for phrase/word highlight).

## default.css (reference)

- `#page-container`: position absolute, full size.
- `.pf`: position relative, overflow hidden.
- `.pc`: position absolute, top/left 0, width/height 100%.
- `.bi`: background image (position absolute, no border).
- `.t`: position absolute, white-space pre, font-size 1px, transform-origin.
- `.-epub-media-overlay-active`: highlight color for read-aloud.

## Summary: what to generate

1. **Paths**: Content root = OPS. Page files = `page-0001.xhtml`, etc. CSS = `page-0001.css`. SMIL = `smil/page-0001.smil`. Images = `images/bg1.webp` (or bg1.jpg).
2. **XHTML**: viewport, default.css + style.css + page-NNNN.css, section → page-container → pf → pc → img.bi → div.t (id per fragment).
3. **CSS**: default.css (layout) + per-page page-NNNN.css with `#id{left:...px;top:...px;}` and optional font-size/family.
4. **SMIL**: In `smil/`, `text src="../page-NNNN.xhtml#id"`, `audio src="../audio/page-NNNN.mp3"` with clipBegin/clipEnd in seconds.
5. **OPF**: OPS/content.opf, manifest with all items (xhtml, page css, smil, audio, images), spine with page-spread, media-overlay and media:duration.
