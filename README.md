# Personal website of Ferdi Koomen

A single static page, there is no build step and there are no dependencies.

```
index.html          The page, styles and script are inline
static/fonts/       Source Sans Pro (Latin subset)
static/gfx/         Favicons
```

Open `index.html` through any static file server to preview it, for example:
```bash
python3 -m http.server
```

The previous version of the site (projects, galleries, Vite build) lives in the `archived` branch.

## Hosting (S3 + CloudFront)
```bash
aws s3 sync . s3://<bucket> --exclude "*" --include "static/*" --include "favicon.ico" --include "robots.txt" --include "sitemap.xml" --cache-control "public, max-age=604800"
aws s3 cp index.html s3://<bucket>/index.html --cache-control "public, max-age=0, must-revalidate"
```
