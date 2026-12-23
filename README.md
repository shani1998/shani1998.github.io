# Portfolio Website

Personal portfolio site: one static HTML page with plain CSS and a little vanilla JS (no framework, no build step). It is served by GitHub Pages from the repo root. `main.go` is a legacy local server and is not needed for the site.

## Running Locally

```bash
# Install dependencies
go mod download

# Run the server
go run main.go

# Open http://localhost:8080
```

## Deployment

The site runs on any platform that supports Go (Heroku, Render, Fly.io, etc.). Set the `PORT` environment variable if needed.

```bash
# Build
go build -o server main.go

# Run
./server
```

## Project Structure

```
├── main.go           # Legacy Go server (serves static files + email endpoint)
├── index.html        # The portfolio page
├── static/           # css/site.css, js/site.js, images
└── templates/        # Redirect stubs (cloud, ml, webdev) to sections of index.html
```

## Contact

The page has no contact form (static hosting cannot run one). It links to email, LinkedIn and GitHub. The email endpoint in `main.go` is legacy and unused by the page.

## License

MIT — feel free to fork and customize.