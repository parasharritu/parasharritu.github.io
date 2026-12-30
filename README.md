# parasharritu.github.io

Personal academic website for **Ritu Parashar**, Ph.D. in Chemical Engineering (HBNI / BARC), built on [Jon Barron's website template](https://jonbarron.info/).

## Structure

- `index.html` — Main academic homepage (bio, journal publications with interactive BibTeX, honors, conference papers, education, and technical expertise)
- `cv.html` — Privacy-safe web CV with print stylesheet (shows Gmail only; phone number and institutional email omitted)
- `data/RituParashar-CV.pdf` — Downloadable PDF generated from `cv.html`
- `data/RituParashar-bio.txt` — Short plain-text academic bio
- `stylesheet.css` — Layout and typography adapted from Jon Barron's template
- `images/` — Profile visual, publication thumbnails, and SVG monogram favicon
- `.nojekyll` — Disables Jekyll processing for direct static GitHub Pages hosting

## Publishing to GitHub Pages (`parasharritu`)

1. Create a public repository named `parasharritu.github.io` under `https://github.com/parasharritu`.
2. Push this local repository to `main`:
   ```bash
   git remote add origin https://github.com/parasharritu/parasharritu.github.io.git
   git push -u origin main
   ```
3. In **Repository Settings → Pages**, set Source to **Deploy from a branch** → `main` / `/ (root)`.
4. The site will be live at `https://parasharritu.github.io/`.

## Replacing the Profile Image

To replace the stylized membrane illustration with a headshot, overwrite `images/profile.jpg` with a square (e.g., `800×800`) portrait photo.
