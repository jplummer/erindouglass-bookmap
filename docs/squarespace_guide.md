# Embedding the Map in Squarespace

There are several ways to add the book location map to your Squarespace site. Choose the method that works best for you.

## Preview Before Embedding

**Always preview your map locally before uploading to Squarespace!**

### Quick Preview

**Serve it, don't just open it:**
```bash
python3 -m http.server 8000 --directory output
```
Then visit `http://localhost:8000` in your browser, which shows `index.html` —
the file you will upload. The style chooser is at `http://localhost:8000/preview.html`.

Double-clicking `output/index.html` in Finder mostly works, but the Stadia map
styles (watercolor, terrain, toner) come back blank when the page is opened as a
file rather than served. That is a quirk of previewing, not a problem with the
map.

This lets you:
- ✅ Check that all books appear correctly
- ✅ Test marker clustering
- ✅ Verify popups show book info
- ✅ Test on different screen sizes
- ✅ Make sure everything looks good before uploading

Once you're happy with the preview, proceed with one of the embedding methods below.

## Before Anything Else: Register Your Domain With Stadia

**Do this first, or the map will be a blank white box on your site.**

The default map style is Stamen Watercolor, served by Stadia Maps. Stadia will
not serve tiles to a page unless it recognizes the domain the page is on. It has
nothing to do with Squarespace and nothing to do with the upload method you pick
below — it happens no matter how the map gets onto the page.

1. Sign in at https://client.stadiamaps.com/ (a free account is enough; the free
   tier covers noncommercial use).
2. Open **Manage Properties**.
3. Under **Authentication Configuration**, add your site's domain — the one
   visitors see in the address bar, e.g. `erindouglass.com`.
4. If your site is also reachable at `www.`, add that too.

No API key is involved anywhere in this project. The domain entry is the whole
authorization mechanism.

**If you would rather not deal with this at all**, switch to a style that needs
no account. Set `default_style: osm` (standard OpenStreetMap) in `books.yaml`,
rebuild, and skip this section entirely. You lose the watercolor look and gain
one less thing that can break.

---

## Method 1: Upload HTML File (Recommended)

This is the simplest method if you have a Squarespace plan that supports file uploads.

### Steps:

1. **Build the map** (if you haven't already):
   ```bash
   python3 build.py
   ```

2. **Upload the HTML file** (`output/index.html`, not `preview.html` — that one
   carries the style-chooser panel and isn't meant for a live page):
   - Go to your Squarespace site settings
   - Navigate to **Settings** → **Files**
   - Upload `output/index.html`
   - Note the URL where it's hosted (e.g., `https://yoursite.com/s/your-file-id/index.html`)

3. **Embed in a page**:
   - Edit the page where you want the map
   - Add a **Code Block**
   - Paste this code (replace with your file URL):
   ```html
   <iframe src="https://yoursite.com/s/your-file-id/index.html" 
           width="100%" 
           height="600" 
           frameborder="0"
           style="border: none;">
   </iframe>
   ```

## Method 2: Code Block with Inline HTML

If you can't upload files, you can paste the HTML directly into a Code Block.

### Steps:

1. **Build the map**:
   ```bash
   python3 build.py
   ```

2. **Copy the HTML**:
   - Open `output/index.html` in a text editor
   - Copy the entire contents

3. **Paste into Squarespace**:
   - Edit your page
   - Add a **Code Block**
   - Paste the HTML code
   - Save

**Note**: This method embeds the entire map code in your page, which may make the page larger.

## Method 3: External Hosting + iframe

Host the map elsewhere (GitHub Pages, Netlify, your own server) and embed via iframe.

### Steps:

1. **Host the map**:
   - Upload `output/index.html` to your hosting
   - Get the public URL

2. **Embed in Squarespace**:
   - Add a **Code Block** to your page
   - Use the iframe code from Method 1 with your hosted URL

### Free Hosting Options:

- **GitHub Pages**: Free, easy setup
- **Netlify**: Free, drag-and-drop deployment
- **Your own server**: If you have one

## Method 4: Custom Page Template (Advanced)

If you have developer access, you can create a custom page template.

1. Upload `output/index.html` to your template files
2. Create a page that uses this template
3. The map will be part of the page structure

## Styling Tips

### Adjust Map Height

In the iframe code, change the `height` attribute:
```html
<iframe ... height="800" ...></iframe>
```

### Full-Width Map

To make the map span the full width of your page:
```html
<div style="width: 100%; margin: 0; padding: 0;">
  <iframe src="..." 
          width="100%" 
          height="600" 
          frameborder="0"
          style="border: none; display: block;">
  </iframe>
</div>
```

### Responsive Height

For a map that adjusts to screen size:
```html
<div style="position: relative; padding-bottom: 75%; height: 0; overflow: hidden;">
  <iframe src="..." 
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: none;">
  </iframe>
</div>
```

## Troubleshooting

### Map Doesn't Show

- Check that the HTML file uploaded correctly
- Verify the URL in the iframe is correct
- Make sure your Squarespace plan supports Code Blocks

### Pins and Controls Appear, But the Map Behind Them Is Blank White

The tile provider is refusing the request. This is almost always the Stadia
domain registration described at the top of this guide. Open your browser's
developer console on the live page and look for 401 responses from
`tiles.stadiamaps.com` — that confirms it. Add the domain in the Stadia
dashboard, or switch `default_style` to `osm` and rebuild.

### Map Looks Small

- Increase the `height` attribute in the iframe
- Try the responsive height method above

### Map Doesn't Update

- Rebuild the map: `python3 build.py`
- Re-upload the new `output/index.html`
- Clear your browser cache

## Recommended Approach

**For most users**: Method 1 (Upload HTML + iframe)
- Clean separation
- Easy to update (just re-upload)
- Doesn't bloat your page code

**If you can't upload files**: Method 2 (Code Block with inline HTML)
- Works on all Squarespace plans
- Everything in one place
- Slightly larger page size

