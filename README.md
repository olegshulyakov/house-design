# House Design · Home Studio

An interactive 3D house tour with first-person and third-person walkthroughs, a floor plan, and editable layout presets.

## Preview locally

Open `index.html` in a WebGL 2 browser, or serve this directory over HTTP:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000/). The page includes the renderer and its assets. Layout edits are saved in the visitor's browser. Use **Redesign → Download this tour** to export an edited layout as a standalone HTML file.

## Publish on GitHub Pages

1. Commit `index.html`, `.nojekyll`, and `README.md` and push `main` to GitHub.
2. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/ (root)**, then click **Save**.

The default preview address is [olegshulyakov.github.io/house-design](https://olegshulyakov.github.io/house-design/). GitHub Pages normally publishes the tour publicly, including the modeled floor plan. [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
