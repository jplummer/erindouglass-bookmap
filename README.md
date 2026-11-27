# Book Location Map

An interactive map showing where books are set, generated from a YAML file.

## Quick Start

This project keeps its dependencies in a virtual environment (`venv/`, already in
the repo folder but not in git). Activate it before doing anything else, or
`python3 build.py` will fail with `ModuleNotFoundError: No module named 'yaml'`.

```bash
# 1. Activate the virtual environment
source venv/bin/activate          # Windows: venv\Scripts\activate

# 2. Edit books.yaml to add your books

# 3. Build the map
python3 build.py

# 4. Preview locally (serve it, don't just open the file)
python3 -m http.server 8000 --directory output
# then visit http://localhost:8000/preview.html
```

Starting from a fresh clone, or if `venv/` is missing or broken:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

To run a single command without activating anything, call the venv's interpreter
directly: `./venv/bin/python build.py`.

`--directory output` serves the built files without moving you out of the project
root, so you can stop the server and run `python3 build.py` again. Running
`cd output` first also works, but `build.py` reads `books.yaml` from the current
directory and will fail until you `cd ..` back.

Note that `http://localhost:8000/` on its own gives you `index.html`, the
production map with no style panel. The chooser is at `/preview.html`.

Opening the file directly with `open` works for the OpenStreetMap and Esri
styles, but the Stadia styles (watercolor, terrain, toner, alidade) come back
blank that way — see "Map Tiles and Authentication" below.

Generates two files:
- `output/index.html` - Clean production version. This is the one you upload.
- `output/preview.html` - Same map plus a panel for trying all 25 map styles and
  six pin styles against the real books. Meant for choosing a look, not for
  uploading.

See `docs/squarespace_guide.md` for embedding instructions.

The plan, with what's built and what's next, is in `docs/plan.md`.

---

## Adding Books

### Minimal Example

```yaml
books:
  - title: "Book Title"
    locations:
      - name: "Paris, France"
```

### Full Example

```yaml
books:
  - title: "The Paris Wife"
    author: "Paula McLain"
    isbn: "9780345521309"
    year: 2011
    genre: "Historical Fiction"
    review: "https://example.com/reviews/paris-wife"
    locations:
      - name: "Paris, France"
      - name: "Brest, France"
        lat: 48.3904  # optional coordinates
        lng: -4.4861
```

**Required:** `title`, `locations` (with `name`)  
**Optional:** `author`, `isbn`, `year`, `genre`, `cover`, `review`

**Tips:**
- Be specific with locations: "Paris, France" not "Paris"
- Covers in `books.yaml` currently point at Open Library (`covers.openlibrary.org`),
  which serves reliably from a web server. `enrich_books.py` still fills in Google
  Books thumbnails, so a newly enriched book may need its `cover:` swapped by hand
- Add explicit `cover: "https://..."` URL to override auto-generated covers

---

## Customizing Appearance

Set defaults at the top of `books.yaml`:

```yaml
default_style: watercolor        # Map style
default_pin_style: burgundy_circle  # Pin style

books:
  - title: "Your Book"
    # ...
```

**Map styles:** `watercolor`, `alidade_smooth`, `alidade_satellite`, `toner_lite`, `terrain`, `osm`, `humanitarian`, `opentopomap`, `esri_world`, and 12 more (see preview.html)

The label- and line-only Stamen washes (`toner_labels`, `toner_lines`,
`terrain_labels`, `terrain_lines`) still work if you name one in `books.yaml`, but
they are meant to composite over a base map rather than stand alone, so they are
not offered in the preview menu.  
**Pin styles:** `burgundy_circle`, `default`, `black_circle`, `small_burgundy_pin`, `small_orange_pin`, `pushpin_emoji`

Use `output/preview.html` to test different combinations visually. Once you've chosen your preferred style, update `books.yaml` with your choices and run `python3 build.py` to regenerate the production map.

---

## Utility Scripts

### Auto-fill Book Metadata

Use `enrich_books.py` to fetch missing metadata (year, genre, cover, etc.) from Google Books API:

```bash
python3 enrich_books.py --dry-run  # preview changes
python3 enrich_books.py            # interactive (asks per book)
python3 enrich_books.py --yes      # auto-approve all
```

Requires ISBNs in `books.yaml` for best results.

### Lookup Book Locations from Wikipedia

Add the `--locations` flag to also search Wikipedia for more specific setting information:

```bash
python3 enrich_books.py --locations --dry-run  # preview location suggestions
python3 enrich_books.py --locations --yes      # auto-approve all
```

This will:
- Search Wikipedia articles for books that only have generic locations (e.g., "United States")
- Extract specific setting details from article text (e.g., "1960s Southern California")
- Suggest adding these more specific locations to your data

Options:
- `--all-locations` - Check all books, not just those with generic locations
- `--book-title "Title"` - Test with a specific book

---

## Map Tiles and Authentication

Different tile providers have different rules, and this is the thing most likely
to break once the map is on a live site.

**Stadia Maps** serves the Stamen styles (`watercolor`, `terrain`, `toner`,
`toner_lite`) and the Alidade styles. It requires authentication. A request with
no API key and no referring domain returns 401, and the map draws as a blank
white square.

**This project uses no API key at all.** Two things make that work:

- **For a live site, register the domain.** Sign in at
  https://client.stadiamaps.com/, open **Manage Properties**, and add the domain
  the map will be served from under **Authentication Configuration**. Stadia then
  accepts requests from pages on that domain with no key in the file. That matters
  because anything shipped to a public page is readable by anyone who views source,
  so a key in the HTML is a key you've given away.
- **For local work, serve the folder.** Stadia accepts unauthenticated requests
  from `localhost`, so `python3 -m http.server 8000` previews every style with
  nothing configured. Opening the file directly is what fails: a `file://` page
  sends no referrer, Stadia returns 401, and those styles come back blank.

**CARTO** (`positron`, `voyager`, `dark`) was removed on 2026-09-10. Those tiles
still return HTTP 200 and a normal-looking PNG, but the image now has API KEY
REQUIRED watermarked diagonally across it. Verified with real browser headers,
so it isn't a User-Agent problem. Getting a free key would fix it, but the key
would have to be embedded in a public HTML file, which is the thing this project
is set up to avoid. `alidade_smooth` from Stadia is the clean light basemap
Positron used to be.

**OpenStreetMap** (`osm`, `humanitarian`, `osm_de`, `cyclosm`) needs no account at
all — only correct attribution and modest traffic, per
https://operations.osmfoundation.org/policies/tiles/. One caveat when testing:
OSM blocks generic library User-Agents, so `curl` gets an "Access blocked" tile
while a real browser gets a real map. Don't conclude the style is broken from a
command-line check alone.

**Esri** (`esri_world`, `esri_world_street`, `esri_world_topo`, `esri_natgeo`)
draws without a key from the public ArcGIS endpoint.

Stadia's free tier is for noncommercial use.

## Troubleshooting

**`ModuleNotFoundError: No module named 'yaml'`:** You are running the system
Python instead of the project's virtual environment. Run `source venv/bin/activate`
first, or call `./venv/bin/python build.py`. The same applies to `geopy` and
`ruamel` import errors.

**Map is blank white where the map should be:** The tile provider is rejecting
the request. If you're on a live site using a Stadia style, register the domain
in the Stadia dashboard. If you're previewing locally, serve the folder over
`http://localhost:8000` rather than opening the file directly. Your browser's
developer console will show 401 responses from `tiles.stadiamaps.com` when this
is the cause.


**Location not found:** Be more specific ("Paris, France" not "Paris") or add coordinates manually:
```yaml
locations:
  - name: "Paris, France"
    lat: 48.8566
    lng: 2.3522
```

**Rate limiting:** First build with many new locations may be slow due to geocoding limits. Subsequent builds use cached coordinates.

**Multiple books in same city:** Pins at identical coordinates are pushed apart
by a random 120–280 km so both stay clickable. That means a second book set in
Paris lands somewhere out near Rouen, and the offset is redrawn on each page
load. Giving the books more specific, different locations avoids it.

---

## File Structure

```
.
├── books.yaml            # Input file
├── build.py              # Build script
├── enrich_books.py       # Metadata enrichment utility
├── cache/
│   └── geocoding.json    # Cached coordinates
└── output/
    ├── index.html        # Production map
    └── preview.html      # Preview with controls
```

---

## How It Works

1. Edit `books.yaml` with book data
2. Script geocodes locations (cached for speed)
3. Generates static HTML with Leaflet.js
4. Upload `output` folder to hosting

**Features:** Automatic geocoding with caching, 26 map styles and six pin styles, book covers, review links, off-screen pin indicators, responsive design.

The output HTML carries its own CSS, JavaScript, and book data inline, but it is not fully standalone: Leaflet loads from a CDN, map tiles from the tile provider, and covers from Open Library. It needs a network connection to draw.

---

## License

[PolyForm Noncommercial License 1.0.0](LICENSE). Free to use, modify, and share
for any noncommercial purpose.
