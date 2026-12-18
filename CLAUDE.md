# CLAUDE.md

## Purpose
Jekyll blog at <https://markov.is-a.dev> (repo `markov177/markov177.github.io`,
default branch `main`). It holds short recap posts about finished projects:
what each one is, why it was made, how it works, and what was learned, written
for people at a high level. GitHub Pages builds it with its built-in Jekyll on
push, so there is no CI.

A planned skill, `blog-wrapup` (to live in `~/coding/claude/skills/blog-wrapup/`),
will draft recap posts into `_posts/` from a finished project's README, git log
and file tree, using `_templates/project-recap.md`. It writes the draft and
stops for review. It never commits or pushes.

## Layout
- `_config.yml`: `remote_theme: pages-themes/hacker@v0.2.0`; plugins
  jekyll-remote-theme, jekyll-feed, jekyll-seo-tag; `exclude` keeps repo-only
  files (README, CLAUDE.md, KICKOFF.md, Gemfile, vendor) out of the site.
- `index.md`: lists `site.posts` newest first (date + linked title).
- `_posts/YYYY-MM-DD-slug.md`: posts. Front matter: `layout: default`, `title`
  (recaps also `date`, `tags`, optional `repo`). The theme's `default` layout
  doesn't print the title, so posts start with `# {{ page.title }}` and a
  date line.
- `_templates/project-recap.md`: recap skeleton. Jekyll ignores `_templates/`.
  Sections: What it is / Why I made it / How it works / What I learned or
  would change / Status and links.
- `CNAME`: `markov.is-a.dev`. **Never touch it.** It points the domain at the site.
- `Gemfile`: `github-pages` (same versions as Pages), `webrick`, and
  `faraday-retry` (silences an Octokit warning). Local preview only.
- `KICKOFF.md`: the original kickoff prompt, excluded via `.git/info/exclude`.

## Local build
```
bundle install          # gems go to vendor/bundle (.bundle/config, untracked)
JEKYLL_GITHUB_TOKEN="$(gh auth token)" bundle exec jekyll serve
```
The token stops the "No GitHub API authentication" warning from
jekyll-github-metadata. The build should print no warnings.

If `bundle` says "running version of Bundler (4.0.2) does not match ... (4.0.3)",
the stray RubyGems from an old root `gem update --system` in
`/usr/lib/ruby/site_ruby/` is back (see `~/.claude/environment-fixes.md`).
Until the user removes it, prefix commands with
`RUBYLIB=$PWD/vendor/ruby-shim`, a directory of symlinks to the packaged
`/usr/lib/ruby/3.4.0/{rubygems,rubygems.rb,bundler,bundler.rb}`. Don't put
all of `/usr/lib/ruby/3.4.0` on `RUBYLIB`: it shadows the bundled `json` gem
and Jekyll crashes.

## Rules
- Arch Linux: pacman (or yay for AUR), never apt. Prefer open-source tools.
- Never run sudo or any root command. Write the command, explain it, and let
  the user run it.
- Commit in small steps with clear messages. Never push without asking: show
  `git status` / `git diff` and wait for a go-ahead.
- Keep it minimal: no extra plugins, themes or JS beyond the ones listed above.
- Posts use `layout: default` (the hacker theme has no other layout).
