# Abstract & Concrete

Personal blog of Arghya C — notes on software, design & everything in between. Live at **[arghya.xyz](https://arghya.xyz)**. (Formerly "AC's Notes" — some brand images still carry the old name.)

Built with [Jekyll](https://jekyllrb.com) + the [Chirpy theme](https://github.com/cotes2020/jekyll-theme-chirpy) (gem-based, v7.6), hosted on GitHub Pages and deployed via GitHub Actions.

---

## Run locally (from scratch)

### macOS

```bash
# 1. Install a modern Ruby (macOS system Ruby is too old)
brew install ruby@3.3

# 2. Put it on PATH (add this line to ~/.zshrc to make it permanent)
export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"

# 3. Clone & install
git clone https://github.com/chakrabar/chakrabar.github.io.git
cd chakrabar.github.io
bundle install

# 4. Run
bundle exec jekyll serve
```

### Windows

```powershell
# 1. Install Ruby+Devkit 3.3.x from https://rubyinstaller.org/downloads/
#    (check "Add Ruby to PATH" during install, then run `ridk install` for MSYS2)

# 2. Clone & install
git clone https://github.com/chakrabar/chakrabar.github.io.git
cd chakrabar.github.io
bundle install

# 3. Run
bundle exec jekyll serve
```

Then open **http://127.0.0.1:4000**. The server auto-rebuilds on file changes; stop with `Ctrl+C`.

> Gotcha: Ruby 4.x is **too new** for this stack (Jekyll 4.4 deps fail) — stick with 3.3.x. `Gemfile.lock` is git-ignored on purpose, each machine regenerates its own.

## Publish

Push to `master` → the `pages-deploy` GitHub Actions workflow builds with Jekyll 4 and deploys to GitHub Pages. Repo setting required: **Settings → Pages → Source: "GitHub Actions"** (NOT "Deploy from a branch" — the legacy builder only has Jekyll 3 and can't build Chirpy).

---

## Build notes & tricks

Things that bite, learned the hard way:

- **Liquid eats code blocks.** Jekyll runs Liquid *before* Markdown, so `{{ }}` inside fenced code (e.g. Go templates, oh-my-posh JSON) still gets parsed — and can kill the whole build with a cryptic error. Wrap such blocks in `{% raw %}...{% endraw %}`. (This broke the site from 2023–2026.)
- **Blank line before code fences.** kramdown swallows a ```` ``` ```` fence into the preceding paragraph/list item if there's no blank line before it — the code ends up inline with literal backticks.
- **`---` under a text line = H2 heading** (setext syntax), not a horizontal rule. Use a blank line before `---` or use `***`.
- **Notes/warnings** are written as blockquotes with prompt classes:
  ```markdown
  > **Note:** something worth highlighting.
  {: .prompt-info }
  ```
  Available: `prompt-info`, `prompt-tip`, `prompt-warning`, `prompt-danger`.
- **Post header image** front matter: `image: { path: /images/..., alt: "..." }` — `alt` doubles as the caption.
- **Image grids**: `<figure class="half">` (2-up) or `<figure class="third">` (3-up) around `<img>` tags, with `<figcaption>` below. Do NOT wrap the `<img>` in your own `<a>` — Chirpy's lightbox handles click-to-zoom and manual anchors leave ghost elements that break the grid.
- **Guest authors**: add to `_data/authors.yml` (`name`, optional `avatar`, optional `url`), then `author: <id>` in the post front matter. Avatar shows as a round thumbnail next to "Written by".
- **Drafts**: new posts default to `published: false` (see [POST_INSTRUCTIONS.md](POST_INSTRUCTIONS.md); older notes also in `_posts/unpublished`, `_posts/wip`).
- **URLs are frozen**: posts use `permalink: /:categories/:title/` in `_config.yml` — every post URL since 2017 keeps working. Don't change it.

## Customizations over stock Chirpy

Everything the theme doesn't do out of the box:

- **Author thumbnail** — posts with `author:` show a small round avatar next to "Written by" (`_layouts/post.html` + CSS; Chirpy only prints the name)
- **Image grids** — `<figure class="half"/"third">` from the old theme render as 2-up/3-up flex grids with captions (custom CSS)
- **Grid ghost fix** — empty `<a>` shells left behind when Chirpy's lightbox adopts old lightbox-wrapped images are hidden via CSS
- **Categories page** — whole category row is clickable (`stretched-link`), and the decorative chevron on leaf categories is hidden
- **Mobile top bar** — shows the site title instead of the layout name ("Post") on article pages (`_includes/topbar.html`)
- **Feed** — 10 entries instead of the theme default 5 (`assets/feed.xml`)
- **Legacy redirects** — `/articles/`, `/blog/`, `/search/` (old theme pages) redirect to the new category pages via plain HTML refresh pages
- **Brand assets** — favicon set (transparent monogram, generated from `assets/img/logo2026/`), sidebar avatar (`assets/img/avatar.jpg`), social preview (`assets/img/social-preview.jpg`, kept under WhatsApp’s 600KB `og:image` limit); Apple/PWA icons kept on solid background since iOS/Android render transparency as black
- **Config** — permalinks frozen to `/:categories/:title/`, Disqus, timezone, kramdown GFM, webmaster verifications

## Theme customizations (re-sync if upgrading Chirpy)

Most of the site rides on the `jekyll-theme-chirpy` gem directly. Local overrides live in:

| File | Why |
|---|---|
| `assets/css/jekyll-theme-chirpy.scss` | figure grids, author avatar, categories UX, all custom CSS |
| `_layouts/post.html` | adds author avatar next to "Written by" |
| `_layouts/categories.html` | whole category row is clickable; dead chevrons hidden via CSS |
| `_includes/topbar.html` | mobile top bar shows site title instead of "Post" |
| `assets/feed.xml` | feed shows 10 posts (theme default is 5) |

To upgrade the theme: bump the gem version in `Gemfile`, `bundle update jekyll-theme-chirpy`, then diff these 5 files against the new gem versions.

## History

Pre-2026 this site used a vendored copy of the *So Simple* theme (Jekyll 3 era). That state is preserved in tag **`so-simple-final`** and branch **`archive/so-simple`** — rollback instructions are in [PR #18](https://github.com/chakrabar/chakrabar.github.io/pull/18).
