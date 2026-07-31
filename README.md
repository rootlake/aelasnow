# Aela Snow — The Rose of Averre

Promo site for *The Rose of Averre* (Book One of *The Lystian Knights*).

Static HTML for GitHub Pages now; same files move cleanly to any host later.

## Local preview

```bash
npx --yes serve .
```

Open the URL it prints (usually `http://localhost:3000`).

## GitHub Pages

1. Create a GitHub repo and push this folder.
2. **Settings → Pages → Deploy from a branch** → `main` / `/ (root)`.
3. Site URL will be `https://<user>.github.io/<repo>/` (or a custom domain later).

Paths are relative, so project pages and a future custom domain both work.

## Later: own hosting

Upload / sync the whole project root (`index.html`, `css/`, `js/`, `assets/`). No build step.

## Assets

See [`assets/README.md`](assets/README.md). Put new graphics in the matching folder; keep print masters in `assets/source/`.
