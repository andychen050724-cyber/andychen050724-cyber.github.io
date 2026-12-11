# Personal website

Source for my personal site, served by GitHub Pages at **https://andychen050724-cyber.github.io**.

Plain HTML, one stylesheet, no build step and no dependencies. Dark mode follows the system
setting; the layout collapses to a single column below 760px.

## Files

```
index.html        the whole site
styles.css        all styling
assets/photo.jpg  portrait shown in the hero  (add this file)
assets/placeholder.svg  fallback shown when photo.jpg is missing
assets/favicon.svg      browser tab icon
```

## Things to replace

1. **Photo** — already in place at `assets/photo.jpg` (4:5, 800×1000). Replace the file to change it.
2. **Username** — replace every `andychen050724-cyber` in `index.html` with your GitHub username.
3. **Email (optional)** — add a `<li>` row back into the contact list if you want one shown.

## Editing locally

Open `index.html` in a browser. To preview with a local server:

```bash
python3 -m http.server 8000
```

## Deployment

Pushing to `main` on the repository named `<username>.github.io` publishes the site within a
minute or two (Settings → Pages → Source: Deploy from a branch → `main` / root).