# Garrins Metàl·lics – Technical documentation

Website of the Garrins Metàl·lics Eurobot 2027 robots, built with [Jupyter Book 2](https://jupyterbook.org) (MyST).

## Run locally

Requires Python 3 and Node.js 22 (npm 10 or later).

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.lock
nodeenv -p --node=22.22.1   # only if the system Node.js is older than 22

cd docs
jupyter-book start          # live preview at http://localhost:3000
jupyter-book build --html   # static site in docs/_build/html
```

The static build must be opened through a web server (for example `python3 -m http.server` inside `docs/_build/html`), not as a file.

## Structure

- `docs/myst.yml`: site configuration and table of contents.
- `docs/academic-years/2026-2027/`: the pages (Garrinator, SIMA robots, web programming).
- `docs/images/`: images and the speed-test video.
- `docs/diagrams/`: interactive diagrams. Copy `_template.html`, edit its `SPEC` object and embed it with `:::{iframe} /diagrams/<name>.html`.

## Deployment

`.github/workflows/deploy.yml` builds the site on every push to `main` and publishes it on GitHub Pages. Pull requests are only built, and the build fails if MyST reports warnings.

One-time setup: in the repository settings, **Pages → Build and deployment → Source: GitHub Actions**.

This site is public: do not add confidential information.
