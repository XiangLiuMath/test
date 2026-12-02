# Guo-Wei Wei — Academic Homepage

A modern, responsive academic homepage for Professor Guo-Wei Wei, based on the content of his [legacy MSU homepage](https://users.math.msu.edu/users/weig/) and current University of Georgia appointments.

## Live review

The current review deployment is available at [guo-wei-wei.xiang6.chatgpt.site](https://guo-wei-wei.xiang6.chatgpt.site). It is private and uses ChatGPT sign-in.

## Local preview

No build step is required. From the repository root, run:

```bash
python -m http.server 8000 --directory dist
```

Then open `http://localhost:8000`.

## Deployment

The included GitHub Actions workflow publishes the repository to GitHub Pages whenever `main` is updated. Before the first deployment, the repository owner must open **Settings → Pages**, select **GitHub Actions** as the source, and then run the workflow from the **Actions** tab. This one-time setting cannot be enabled by the connected GitHub app.

## Structure

- `dist/index.html` — content and page structure
- `dist/styles.css` — responsive design and visual system
- `dist/script.js` — navigation, reveal effects, progress indicator and software filters

