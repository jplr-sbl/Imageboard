# Hako on GitHub Pages

This folder is ready to upload as-is:

- `index.html` — the whole app in one file (no build step, nothing else needed)
- `.nojekyll` — tells GitHub Pages to serve the files exactly as they are

## Option A: your own `username.github.io` site (recommended)

1. On github.com, create a repository named exactly **`YOUR-USERNAME.github.io`**
   (replace `YOUR-USERNAME` with your GitHub username).
2. In the new repo, choose **Add file → Upload files**, and upload both
   `index.html` and `.nojekyll` from this folder. Commit directly to `main`.
3. Go to **Settings → Pages**. Under “Build and deployment”, choose
   **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
   (For a `username.github.io` repo this is usually already selected.)
4. Wait about a minute, then visit **`https://YOUR-USERNAME.github.io/`**.

## Option B: a project repo

1. Create any repository, e.g. named `hako`.
2. Upload `index.html` and `.nojekyll` to the repo root; commit to `main`.
3. **Settings → Pages → Deploy from a branch** (`main`, `/ (root)`), save.
4. Visit **`https://YOUR-USERNAME.github.io/hako/`**.

## Notes

- Because the page now has a real `https://` address, Danbooru loads its
  pictures directly and its videos play inline — no proxy note, no local server.
- Safebooru, Konachan and yande.re still go through a public relay
  (~20 requests/minute), as before.
- Your saved list is stored in your browser (localStorage) for that address.
  Use **Back up list / Restore list** in the Saved view to move it between
  browsers or devices.
- To update: re-upload `index.html` (replace the old one) and commit; Pages
  rebuilds within a minute or two. Hard-refresh the page if you still see
  the old version.
- If the page is blank after a few minutes, check **Settings → Pages** for a
  build error, and make sure the file is named exactly `index.html`
  (lowercase) in the repository root.
