# danielbarco.ch

Personal site: Jekyll with the GitHub Pages `minimal` theme and custom styles (`assets/css/style.scss`).

- `index.md` is the home page (About, News, Publications, Projects)
- `_config.yml` holds the sidebar profile and links
- `projected-energy-matching/` is the PEM project page (layout: `_layouts/project.html`)
- To add a project page, copy `projected-energy-matching/` and edit its front matter

## Publish

1. Push these files to the `main` branch of `danielbarco/danielbarco.github.io`.
2. Repo **Settings → Pages**: Source = "Deploy from a branch", Branch = `main` / `(root)`.
3. The site appears at https://danielbarco.github.io within a minute or two.

## Custom domain (danielbarco.ch)

1. Buy `danielbarco.ch` at any .ch registrar (e.g. Infomaniak, Hostpoint, Cloudflare).
2. In the registrar's DNS settings add:

   | Type  | Name  | Value |
   |-------|-------|-------|
   | A     | @     | 185.199.108.153 |
   | A     | @     | 185.199.109.153 |
   | A     | @     | 185.199.110.153 |
   | A     | @     | 185.199.111.153 |
   | AAAA  | @     | 2606:50c0:8000::153 |
   | AAAA  | @     | 2606:50c0:8001::153 |
   | AAAA  | @     | 2606:50c0:8002::153 |
   | AAAA  | @     | 2606:50c0:8003::153 |
   | CNAME | www   | danielbarco.github.io |

3. Recommended: GitHub **Settings → Pages → Verified domains**, verify `danielbarco.ch` (protects against takeover).
4. Repo **Settings → Pages → Custom domain**: `danielbarco.ch` (the `CNAME` file in this repo already sets it). Once DNS checks pass, tick **Enforce HTTPS**.

Note: with a custom domain on this user site, the old React portfolio at `danielbarco.github.io/portfolio` will then be served at `danielbarco.ch/portfolio`. Disable Pages on the `portfolio` repo if you don't want that.

## Preview locally

```
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

## TODO

- Google Scholar URL in `_config.yml`
- PEM: code link (commented out in `projected-energy-matching/index.md`)
- CSCS news item: date and grant details
- Optional CV: add `assets/docs/CV.pdf` and list it under `author.docs`
