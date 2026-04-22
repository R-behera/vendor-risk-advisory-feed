# Vendor Risk Advisory Feed

Procurement and platform teams need a continuous advisory feed for vendor and dependency risk across critical systems.

Inspired by [google/osv.dev](https://github.com/google/osv.dev).

## What is included

- Production-style FastAPI app scaffold
- 3D GitHub Pages landing page
- Upstream issue and pull request review memo
- Docker, Compose, CI, and smoke test

## Run locally

```bash
pip install -r requirements.txt
uvicorn src.app.main:app --reload
```

## Pages target

`https://r-behera.github.io/vendor-risk-advisory-feed/`
