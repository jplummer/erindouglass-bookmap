# Implementation Plan: Book Location Map

## Project Overview

Static interactive map showing where reviewed books are set.

**Features:**
- YAML input file for easy editing
- Python build script for generation
- Leaflet.js for interactive mapping
- Individual pins with a random 120-280 km offset for duplicate coordinates
- Off-screen indicators showing hidden pins
- 21 map style options in the preview menu (Stadia/Stamen, OSM, Esri, OpenTopoMap,
  CyclOSM); four label/line overlay styles remain available but unlisted
- 6 pin style options
- Dual output: production + preview with style chooser
- Single-file HTML output (inline CSS, JS, and book data; external CDN, tiles, covers)

---

## Current Status

✅ **READY TO DEPLOY** - Working and complete; not yet live on Erin's site (as of 2026-09-10)

**Completed:**
- 44 books with covers and review links in books.yaml
- Build script with YAML validation and geocoding cache
- Self-contained HTML output (production + preview)
- Format documentation in books.yaml
- Multiple map/pin styles (default: watercolor map, burgundy circles)
- Cover images from Open Library (switched from Google Books in febee22 for CORS reliability on web servers)
- Metadata enrichment tool (`enrich_books.py`) for auto-filling book data from Google Books API
- Combined README with setup and user guide
- Squarespace embedding instructions

**Not Yet Verified:**
- Squarespace embedding in production (instructions provided)
- Some locations may need refinement (some are generic like "United States",
  which geocodes to the country centroid and then gets offset, producing the
  cluster over the American Midwest)

**Known Limitations:**
- Geocoding may fail for ambiguous location names
- Book covers depend on Open Library having them indexed by ISBN
- `enrich_books.py` still writes Google Books cover URLs, so newly enriched books
  are inconsistent with the rest of `books.yaml` and may not load from a server.
  Open bug; swap the `cover:` by hand until the script is fixed.

---

## Project Structure

```
erindouglass-bookmap/
├── books.yaml              # Input file - includes format docs
├── build.py                # Build script
├── enrich_books.py         # Utility to auto-fill metadata from APIs
├── requirements.txt        # Python dependencies
├── output/
│   ├── index.html          # Production: clean, for Squarespace
│   └── preview.html        # Preview: with style chooser panel
├── cache/
│   └── geocoding.json      # Cached coordinates (auto-generated)
├── docs/
│   ├── plan.md             # This file
│   └── squarespace_guide.md
└── README.md               # Setup, usage, and user guide
```

**Note:** HTML template and CSS are embedded directly in `build.py` and generated inline in the output HTML files (self-contained approach).

---

## Technical Decisions

### Dependencies
- **Python 3.7+**
- **pyyaml**: YAML parsing
- **ruamel.yaml**: YAML editing with formatting preservation
- **geopy**: Geocoding with Nominatim
- **python-dotenv**: Environment configuration

### Geocoding Service
- **Nominatim** (OpenStreetMap)
  - Free, no API key
  - Rate limit: 1 req/sec
  - Caching mitigates rate limits

### Map Library
- **Leaflet.js** (CDN)
- **Marker clustering was removed.** Duplicate coordinates get a random offset
  instead, which keeps individual books clickable at the cost of pin accuracy.
- **Stamen Watercolor via Stadia Maps** is the current default (`books.yaml`),
  which requires domain authentication on any live site. `alidade_smooth`, also
  Stadia, is the code-level fallback.
- **CARTO styles removed 2026-09-10.** Their tiles return 200 with an API KEY
  REQUIRED watermark burned into the image. A key would have to ship inside a
  public HTML file, so the styles went instead.

### Output Format
- **Single-file HTML**: all CSS/JavaScript embedded inline
- Book data embedded as JSON
- Runtime dependencies: Leaflet from unpkg, tiles from the chosen provider,
  covers from Open Library
- Upload `output/index.html` only. `preview.html` is the style-chooser build.
- No API key anywhere: Stadia authenticates by registered domain, and accepts
  unauthenticated localhost requests for local previews.

---

## Optional Next Steps

**Note:** The project is functional as-is. These are optional improvements:

1. Register Erin's domain as a Stadia property, then deploy to Squarespace and
   verify embedding works. Without the property the watercolor tiles 401.
2. Refine generic locations to be more specific where needed
3. Fix `enrich_books.py` to emit Open Library cover URLs, matching the data

---

## Future Enhancements (If Needed)

**Note:** Keep it simple. Only add these if there's a real need:

1. **Filtering/Search**: Only if managing many books becomes difficult
2. **Auto-deploy**: Only if manual build becomes a burden

**Philosophy:** This is a simple tool. Avoid feature creep. If it works for the use case, leave it alone.
