# AGENTS.md

## Cursor Cloud specific instructions

This is a static HTML/CSS/JS web application (no build step, no package manager, no backend). The main entry point is `index.html`.

### Running the app

Serve the project root with any static file server:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080` in a browser. Internet access is required because `index.html` loads `proj4js` from a CDN (`cdnjs.cloudflare.com`).

### Notes

- There is no build, lint, or test tooling in this repository. No `package.json`, `Makefile`, or CI config exists.
- `styles.css` and `script.js` are present in the repo but **not referenced** from `index.html`; all styles and JS are inline in the HTML file.
- The app converts Argentine Gauss-Kruger (SDG) projected coordinates to WGS84 lat/lon using the proj4js library.
