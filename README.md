# Petalbrook

Static website, recovered from deployed version 84.

The complete site is in `dist/`. To run locally:

```sh
python3 -m http.server 8000 --directory dist
```

Open http://localhost:8000. In GitHub, choose Settings → Pages → Build and deployment → Source → GitHub Actions. Changes pushed to main automatically deploy the static directory through .github/workflows/pages.yml.
