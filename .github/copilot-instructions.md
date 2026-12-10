# Copilot Instructions for napoleon-bon-appetit

This is the **Jekyll** source for the static marketing/fan site of the web series
"Napoleon Bon Appétit", built with the `github-pages` gem and the `minima` theme,
and served via GitHub Pages (custom domain configured in `CNAME`).

## Build / serve / test

No JavaScript tooling, test suite, or linter exists in this repo — it's plain Jekyll + Ruby.

```bash
bundle install           # install gems (first time / after Gemfile changes)
bundle exec jekyll serve # local dev server with live rebuild, http://localhost:4000
```

On Apple Silicon (arm64) macOS, `bundle install` can fail to build the native `ffi`
gem (`ffi_prep_closure_loc() in -lffi... no`). Fix by pointing the build at Homebrew's
libffi before installing:

```bash
bundle config build.ffi --with-ldflags="-L$(brew --prefix libffi)/lib" --with-cppflags="-I$(brew --prefix libffi)/include"
bundle install
bundle exec jekyll build # one-off build to _site/
```

There is no CI workflow in `.github/`; GitHub Pages builds the site automatically from
the pushed branch. Validate changes by running `jekyll build`/`serve` and checking the
rendered output in `_site/` or the local server — there are no automated tests to run.

## Architecture

- `_config.yml` — global site settings (title, description, theme, plugins). It is
  **not reloaded** by `jekyll serve`; restart the server after editing it.
- `_layouts/` — `default.html` wraps every page with `head.html` (from the `minima`
  theme, not in this repo) plus the local `header.html`/`footer.html` includes.
  `home.html` and `news.html` extend `default` and render lists of posts.
- `_includes/header.html` — site nav; it builds links from `site.pages` (or
  `site.header_pages` if set) by reading each page's front-matter `title`, so a page
  only appears in the nav if it defines a `title`.
- `_posts/` — one file per blog post, imported from a legacy WordPress export. Front
  matter carries WordPress-era fields (`id`, `guid`, `permalink`, `author`) in addition
  to standard Jekyll `title`/`date`/`categories`/`tags`.
- `cast-crew.md`, `index.markdown`, `news.md` — top-level pages, each with
  `layout: page` or `layout: home`/`news` front matter.
- `wp-content/` — static assets (images) carried over from the WordPress import;
  referenced directly by relative path from posts/pages.
- `assets/main.scss` — overrides on top of the imported `minima` theme (gradient
  background, header/nav tweaks); compiled by Jekyll's Sass processor.

## Conventions

- **Permalinks are type-based, not filename-based**: posts set an explicit
  `permalink:` in front matter grouped by content type —
  `/video/<slug>/` (episodes), `/people/<slug>/` (cast/crew bios), `/photos/<slug>/`,
  `/news/<slug>/` (announcements/press). When adding a post, pick the permalink prefix
  matching its content type rather than relying on Jekyll's default post URL.
- **Categories drive page listings**: `home.html` and `news.html` iterate
  `site.categories.Featured` / `site.categories.News` — a post must include the
  matching value under `categories:` (e.g. `News`, `Video`, `People`, `Photos`,
  `Featured`) to show up on those pages. Existing categories/tags in use: `Cast`,
  `Episode`, `News`, `People`, `Photos`, `season1`, `season2`, `Sticky`, `Video`.
- Front matter on posts/pages uses the legacy WordPress fields (`id`, `guid`,
  `author`) even though they aren't used by current layouts — keep this shape
  consistent when adding content so imports/diffs stay uniform with existing posts.
- `cast-crew.md` is a hand-maintained Markdown table per episode (most recent first)
  linking to `/people/<slug>/` pages; update it when adding a new episode or cast page.
