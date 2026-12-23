# CLAUDE.md

## Purpose
Jekyll blog at <https://markov.is-a.dev> (repo `markov177/markov177.github.io`,
default branch `main`). It holds recap posts about finished projects, kept as
documentation and a timeline for the owner, not as posts of interest to others:
what each one is, why it was made, how it works (technical detail, each
technology with its role, a docs link and how it came to be used), and which
problems came up, mainly with user-defined templates and rules. GitHub Pages
builds it with its built-in Jekyll on push, so there is no CI.

The `blog-wrapup` skill (in `~/coding/claude/legacy/skills/blog-wrapup/`)
drafts recap posts into `_posts/` from a finished project's README, git log
and file tree, using `_templates/project-recap.md`. It writes the draft and
stops for review. It never commits or pushes.

## Layout
- `_config.yml`: `remote_theme: pages-themes/hacker@v0.2.0`; plugins
  jekyll-remote-theme, jekyll-feed, jekyll-seo-tag; `exclude` keeps repo-only
  files (README, CLAUDE.md, KICKOFF.md, Gemfile, vendor) out of the site.
- `_layouts/default.html`: copy of the hacker v0.2.0 layout; the only change
  is the header button, "GitHub profile" (`site.github.owner_url`) in place
  of "View on GitHub" (this repo), and posts include `_includes/post-footer.html`.
  Re-copy it if the theme version changes, then re-apply both changes.
- `_includes/post-footer.html`: post footer with a self-link (absolute URL)
  and links to the owner's repos: `repo` from front matter plus every
  `https://github.com/<owner>/<repo>` in the post body, de-duplicated. The owner
  is `site.github.owner_url`.
- `index.md`: lists `site.posts` newest first (date + linked title).
- `_posts/YYYY-MM-DD-slug.md`: posts. Front matter: `layout: default`, `title`
  (recaps also `date`, `tags`, optional `repo`). The theme's `default` layout
  doesn't print the title, so posts start with `# {{ page.title }}` and a
  date line.
- `_templates/project-recap.md`: recap skeleton. Jekyll ignores `_templates/`.
  Sections: What it is / Why this was made / How it works / What I learned or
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
The preview normally runs as the user service
`systemd/markov-blog-preview.service` (linked into `~/.config/systemd/user`;
`systemctl --user start|stop|status markov-blog-preview`, log via
`journalctl --user -u markov-blog-preview`). If it's running, port 4000 is
taken: use it, or build to a temp dir with `jekyll build -d /tmp/...`.
The token stops the "No GitHub API authentication" warning from
jekyll-github-metadata. The build should print no warnings.

If `bundle` reports a Bundler version mismatch, see the Ruby/bundler entry in
`~/.claude/environment-fixes.md` (stray RubyGems in `/usr/lib/ruby/site_ruby/`,
removed 2026-12-18).

## Rules
- Arch Linux: pacman (or yay for AUR), never apt. Prefer open-source tools.
- Never run sudo or any root command. Write the command, explain it, and let
  the user run it.
- Commit in small steps with clear messages. Never push without asking: show
  `git status` / `git diff` and wait for a go-ahead.
- Keep it minimal: no extra plugins, themes or JS beyond the ones listed above.
- Posts use `layout: default` (the hacker theme has no other layout).
