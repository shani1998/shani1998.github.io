# Portfolio Website

Personal portfolio site: one static HTML page with plain CSS and a little vanilla JS. There is no framework and no build step.

## Running Locally

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Deployment

GitHub Pages serves the site from the root of `master`. Merging to `master` publishes it.

## Project Structure

```
├── index.html        # The portfolio page
├── static/           # css/site.css, js/site.js, images
└── templates/        # Redirects from old page addresses to sections of index.html
```

## License

MIT — feel free to fork and customize.
