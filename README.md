# miofolio

Portfolio website of **Mio Mendiola**: photographer, videographer and creative director.

It's a static site: `index.html` plus the `img/` folder (full-size photos, with grid thumbnails in `img/t/`). It doesn't need a build step.

## Publish with GitHub Pages

1. Make sure the repository is **public**.
2. Go to **Settings → Pages**.
3. Under *Build and deployment*, set **Source** to *Deploy from a branch*. Pick branch **main** and folder **/ (root)**, then click **Save**.
4. After a minute or two the site will be at `https://mmndl.github.io/miofolio/`.

## Updating photos

- To swap a photo, replace its file in `img/` with one of the same name. If the new photo is a different size, also replace the matching thumbnail in `img/t/`.
- The photo dimensions and project list are in the `<script>` at the bottom of `index.html`.
