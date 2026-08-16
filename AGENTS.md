# AGENTS.md

## Cursor Cloud specific instructions

This repository is the **Minima** Jekyll theme used as a personal GitHub Pages site. It is a
Ruby/Jekyll static site — there is no compiled application, just `jekyll build` / `jekyll serve`.

### Ruby toolchain (important, non-obvious)

- The site MUST run on **Ruby 2.7.x** (installed via `rbenv` at `~/.rbenv`, set as the global
  version). Do **not** use the system Ruby 3.2 from apt: the repo pins `bundler ~> 1.15` and
  `jekyll ~> 3.5`, and Bundler 1.x calls `String#untaint`, which was removed in Ruby 3.2, so the
  pinned toolchain cannot install/run there.
- `ruby`, `gem`, `bundle`, `bundler`, `jekyll`, and `rake` are symlinked from the rbenv shims into
  `/usr/local/bin`, so they resolve to Ruby 2.7 in any shell (including non-interactive ones)
  without needing `rbenv init`. `rbenv` is also initialized in `~/.bashrc` for interactive use.
- Bundler **2.4.22** is used (the last 2.x supporting Ruby 2.7). The 3.5-era gemspec originally
  pinned `bundler ~> 1.15`, which blocks any modern Bundler's resolver; this was relaxed to
  `>= 1.15` in `minima.gemspec`. Bundler 1.17.3's old resolver also cannot backtrack modern
  platform gems (e.g. `ffi`), so a 2.x resolver is required.
- `kramdown-parser-gfm` is added in the `Gemfile`. Jekyll defaults to GFM markdown input and
  kramdown 2.x (required by Jekyll 3.9+) ships the GFM parser as a separate gem (normally provided
  by the `github-pages` gem, which this repo does not use). Without it, `jekyll build` fails with a
  `kramdown-parser-gfm` dependency error.

### Build / test / run

- Build: `bundle exec jekyll build` (or `script/build`). Output goes to `_site/` (gitignored).
- Test / CI check: `script/cibuild` — builds the site, asserts `_site/index.html` exists, then runs
  `gem build minima.gemspec`. This is the closest thing to a test/lint suite.
- Dev server: `script/server` (i.e. `bundle exec jekyll serve`), served at `http://127.0.0.1:4000`.
  It watches for changes and auto-regenerates. Add `--host 127.0.0.1 --port 4000` explicitly if
  needed.

### Gotchas

- **Future-dated posts are not published** by default. A post whose `date:` front matter is in the
  future is silently skipped unless you serve/build with `--future`. Use a past date for demo posts.
- The gemspec calls `git ls-files` and the repo tracks files with non-ASCII names (e.g.
  `_posts/Jekyll 使用指南.md`), so Ruby needs a UTF-8 locale to parse the gemspec. The pod already
  sets `LANG=en_US.UTF-8`; do not run tooling with a stripped/`C` (ASCII) locale.
