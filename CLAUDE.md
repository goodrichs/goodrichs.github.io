# goodrichs.net

The Goodrich family site: an old blog (posts 2008–2011) and the annual Christmas letter archive (2008–present). Jekyll 4, deployed to GitHub Pages via GitHub Actions at https://www.goodrichs.net.

## Commands

```sh
bundle install
bundle exec jekyll serve          # http://localhost:4000, live reload
JEKYLL_ENV=production bundle exec jekyll build   # what CI runs
```

Ruby version lives in `.ruby-version` (asdf reads `.tool-versions`; keep both in sync). CI reads `.ruby-version`.

## Deploy

- `.github/workflows/deploy.yml` builds on every PR to `main` and builds + deploys on push to `main`.
- Pages source must be set to **GitHub Actions** in repo settings, otherwise GitHub silently builds `main` with its own legacy Jekyll 3 and ignores the Gemfile.
- `Gemfile.lock` is committed so CI uses the same gem versions as local. After `bundle update`, run a production build before committing.
- `main` is the only working branch. `master` is a dead legacy branch; don't use it.

## Layout of the repo

| Path | What it is |
|------|------------|
| `_posts/` | Blog posts. Front matter: `title`, `date`, `description`, `categories`, `thumbnail` (used as the card background on the homepage). |
| `index.html` | Homepage: hero video + post cards. |
| `xmas.md` | `/xmas/` landing page. The list of years is **hand-written HTML**, newest first. |
| `xmas/YYYY/` | Per-year Christmas content. 2018+ is just `christmasYYYY.pdf`. 2011–2016 are standalone mini-sites. |
| `_xmas/` | Jekyll collection used by the 2012/2013 per-person pages. |
| `images/` | All images (~100 MB). Christmas card art is in `images/xmasYYYY/`. |
| `_layouts/`, `_includes/` | Site theme plus one-off layouts for 2012–2016 Christmas sites. |
| `css/main.css` | The whole site theme. Plain CSS with custom properties, no framework, no Sass. |

## Adding a Christmas letter (the yearly task)

1. Add the PDF at `xmas/YYYY/christmasYYYY.pdf`.
2. Add a square card image at `images/xmasYYYY/square.jpg`.
3. In `xmas.md`: update the `xmas-blurb` paragraph to point at the new PDF, and add a new `<li>` at the top of the list, copying the previous year's markup.

## Theme

"Warm scrapbook": Boogaloo (display) + DM Sans (body) from Google Fonts in `_includes/head.html`; cream background, midnight navy nav, coral and gold accents. Colors and spacing are CSS custom properties at the top of `css/main.css`. Change them there rather than hard-coding values.

## Conventions and gotchas

- **Leave the 2012–2016 Christmas layouts alone** unless asked. They're intentionally frozen snapshots with their own Bootstrap/jQuery/gallery assets (`xmas_2012`…`xmas_2016`, `xmas_person`). Don't pull the main theme into them or "modernize" them in passing.
- Every external resource must be `https://`; the site is served over HTTPS and `http://` assets get blocked.
- `feed.xml` at the root is a hand-written RSS template and overrides the feed jekyll-feed would generate.
- Old posts reference `{{urls.media}}`, which is undefined and renders as an empty string, so image paths still resolve. Harmless; don't "fix" it by defining it.
- Comments on posts use Disqus (shortname `goodrichsnet`).
- Don't commit `_site/`, `.jekyll-cache/`, or `.DS_Store` (already gitignored).
