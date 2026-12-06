# michal-borsiak.github.io

Personal portfolio / CV page. Plain static HTML + CSS, no build step.

- `index.html` – content (sourced from `~/Documents/_private/_cv/cv-michal-borsiak.html` and `portfolio-michal-borsiak.html`)
- `style.css` – styles (dark by default, light via system setting, responsive)
- `.nojekyll` – serve files as-is on GitHub Pages

Preview locally:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

Publish (when ready): create a public repo named `michal-borsiak.github.io`, push `main`, and Pages serves it at https://michal-borsiak.github.io.
