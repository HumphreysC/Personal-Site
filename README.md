# ENGRG 3900 portfolio template

A one-page leadership portfolio website with a blueprint-style truss bridge. Each joint of the bridge links to one section. Everything is blank and ready to fill in.

## What's in this folder

```
index.html            the whole site (styles and script are inside it)
images/collage.jpg    your purpose photo or collage (add it yourself)
images/semester/      your semester photos: 01.jpg, 02.jpg, ... (add them yourself)
.nojekyll             tells GitHub Pages to serve the files as-is
README.md             this file
```

Missing photos show up as dashed empty slots, so the site looks fine before you add any.

## Fill it in

1. Open `index.html` in any text editor (VS Code, Notepad, TextEdit in plain-text mode).
2. Search for **Fill in** and replace each placeholder with your own words.
3. Once a box holds your real content, delete `ph` from its `class="..."` to remove the dashed outline.
   Example: `<p class="ph"><b>Fill in:</b> ...</p>` becomes `<p>My purpose is ...</p>`.
4. Search for **Your name** and replace it (header, drawing title block, footer).
5. Near the bottom of `index.html`, under **EDIT HERE**, change:
   - `photos`: file names, captions and sizes for the gallery (`"w"` wide, `"t"` tall, `"w t"` big, `""` normal). Add or remove lines for more or fewer photos. `.mp4` videos work too, with a `.jpg` poster of the same name next to them.
   - `values` and `valueNames`: your five core values.
   - `quotes`: best-self feedback quotes and who said them.
   - `strengths`: your top five strengths in order.
   Items that still start with `Fill in` keep the dashed placeholder look automatically.
6. Personality scales: rename "Preference A / Preference B" and set `data-pos` from 0 (fully left) to 100 (fully right) to place each marker.
7. Open `index.html` in your browser to check it.

Tip: shrink photos to about 1600 px on the long side before uploading so the page loads fast.

## Put it online with GitHub Pages

1. Sign in at github.com and click **New repository**.
   - Name it `yourusername.github.io` for the address `https://yourusername.github.io`, or any name (for example `engrg3900`) for `https://yourusername.github.io/engrg3900`.
   - Make it **Public**, then **Create repository**.
2. Click **uploading an existing file** (or **Add file → Upload files**) and drag in everything from this folder, keeping the `images` folder. Click **Commit changes**.
   - `.nojekyll` is a hidden file on some computers. If it doesn't upload, click **Add file → Create new file**, name it `.nojekyll`, leave it empty and commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**.
4. Wait a minute or two and refresh the Pages settings. Your link appears at the top.

To update the site later, upload the changed files to the same repository (same names replace the old ones). The site rebuilds on its own.

### Using git instead

```bash
cd path/to/this/folder
git init
git add .
git commit -m "ENGRG 3900 portfolio"
git branch -M main
git remote add origin https://github.com/yourusername/your-repo-name.git
git push -u origin main
```

Then do step 3 above.

## Notes

- File names are case-sensitive on GitHub Pages: `01.JPG` and `01.jpg` are different files.
- The fonts load from Google Fonts; everything else is in this folder.
- The site follows the visitor's light or dark mode setting.
