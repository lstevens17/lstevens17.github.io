# lewisstevens.science

Plain HTML and CSS: no build step, no framework. GitHub Pages serves it as is.

```
index.html          Bio
research.html       Current Research
publications.html   Publications (copy an <li class="pub"> block to add one)
cv.html             CV summary + PDF download
contact.html        Contact
404.html            Page-not-found page
CNAME               Tells GitHub Pages to use lewisstevens.science
assets/style.css    All styling. The colours are the variables at the top.
assets/headshot.jpg
assets/cv.pdf       ← ADD THIS (the "Download CV" buttons point here)
assets/research-*.png
assets/worms/       worm-1.svg (bottom-left), worm-2.svg (top-right): swap in your own
assets/fonts/       Inter, hosted on the site itself
```

## Replacing the old site in lstevens17.github.io

Your repository already has GitHub Pages and the `lewisstevens.science` domain set up,
so this only swaps the files. From a terminal:

```bash
git clone https://github.com/lstevens17/lstevens17.github.io.git
cd lstevens17.github.io

git rm -r -q .                                   # clear out the old files (.git stays)
unzip ~/Downloads/lewisstevens-site.zip -d .     # adjust the path to wherever the zip is
cp ~/path/to/your_cv.pdf assets/cv.pdf           # add your CV

git add -A
git commit -m "New site"
git push
```

This also removes the leftover template files (`.travis.yml`, `.github/`), which the site doesn't need.

Then check:
1. **Actions** tab: a "pages build and deployment" run goes green in about a minute.
2. **Settings → Pages**: the custom domain still reads `lewisstevens.science` and
   **Enforce HTTPS** is ticked.
3. Visit https://lewisstevens.science (hard-refresh with Cmd/Ctrl+Shift+R if you still see the old site).

### No terminal? Do it on github.com
1. Open the repo → **Add file → Upload files** → drag in everything from the unzipped folder → **Commit**.
   Files with the same name (`index.html`, `CNAME`) get overwritten.
2. Delete the old leftovers one by one (open the file → ⋯ menu → **Delete file**):
   `style.css`, `.travis.yml`, and the old images in `assets/`.

## Previewing locally
```bash
python3 -m http.server     # in the site folder, then open http://localhost:8000
```

## Day-to-day edits
Edit any file on github.com (pencil icon → Commit). The change is live in about a minute.
