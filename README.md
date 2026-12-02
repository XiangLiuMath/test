# Guo-Wei Wei — Academic Homepage

A modern, responsive academic homepage for Professor Guo-Wei Wei, based on the content of his [legacy MSU homepage](https://users.math.msu.edu/users/weig/) and current University of Georgia appointments.

## Local preview

No build step is required. From the repository root, run:

```bash
python -m http.server 8000 --directory dist
```

Then open `http://localhost:8000`.

## Deployment

The included GitHub Actions workflow publishes the repository to GitHub Pages whenever `main` is updated. It can also be started manually from the Actions tab.

## Structure

- `dist/index.html` — content and page structure
- `dist/styles.css` — responsive design and visual system
- `dist/script.js` — navigation, reveal effects, progress indicator and software filters

