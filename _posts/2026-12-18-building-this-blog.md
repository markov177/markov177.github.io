---
layout: default
title: "Building this blog"
date: 2026-12-18
published: false   # superseded by 2026-12-23-building-this-blog.md; kept for comparison
tags: ["jekyll", "github-pages", "meta"]
repo: "https://github.com/markov177/markov177.github.io"
---

# {{ page.title }}

<p class="post-date">{{ page.date | date: "%Y-%m-%d" }}{% if page.tags.size > 0 %} · {{ page.tags | join: ", " }}{% endif %}</p>

## What it is

A static site for short project recaps, written mainly as my own documentation and timeline. It is served at markov.is-a.dev by GitHub Pages from https://github.com/markov177/markov177.github.io (branch `main`). There is no CI and no build step of my own: a push is the deploy.

Timeline, from the git history:
- 2026-11-05: repo created with a placeholder page and `remote_theme` set to the hacker theme.
- 2026-12-13: `CNAME` added for the custom domain.
- 2026-12-17: turned into a blog: Gemfile, plugins, `index.md`, first post, post template, README and CLAUDE.md.
- 2026-12-18: custom post footer, header button change, systemd unit for the local preview, and this post.

## Why this was made

From the initial prompt (its Goal): turn the placeholder repo into a Jekyll blog on GitHub Pages, so that a wrapup step at the end of each of my projects can add a short recap post about it. That session covered the blog only; the wrapup skill was planned as a second phase. On 2026-12-18 the posts' purpose was narrowed to my own documentation and timeline, rather than writing for outside readers.

Related projects:
- `blog-wrapup`: the Claude Code skill and scripts that draft posts for this blog (the planned second phase). No post about it yet.

## How it works

**[Jekyll](https://jekyllrb.com/docs/)** is the static site generator. It turns `_posts/YYYY-MM-DD-slug.md` (Markdown plus front matter) into HTML. Here it is the built-in Jekyll that GitHub Pages runs on every push, so it only has to produce the same output locally. `_config.yml` sets `url`, `title`, `description`, and an `exclude` list that keeps repo-only files (`Gemfile*`, `vendor`, `systemd`, `README.md`, `CLAUDE.md`, `KICKOFF.md`) out of the published site.

**[GitHub Pages](https://docs.github.com/en/pages)** hosts it. Pages restricts which plugins and theme sources are allowed, which is why the `Gemfile` is just the [`github-pages`](https://pages.github.com/versions/) gem (it pins the same Jekyll and plugin versions Pages uses), plus `webrick` (needed by `jekyll serve` on Ruby 3) and `faraday-retry` (silences an Octokit warning). The custom domain is the one-line `CNAME` file ([docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)); it must not be touched or the domain detaches.

**[Liquid](https://jekyllrb.com/docs/liquid/)** is Jekyll's template language (`{% raw %}{{ }}{% endraw %}` output, `{% raw %}{% %}{% endraw %}` logic). It is used in three places:
- `index.md` loops over `site.posts` (newest first by default) and prints date, link and title.
- Posts start with `# {% raw %}{{ page.title }}{% endraw %}` and a date line, because the theme's layout doesn't print the title.
- `_includes/post-footer.html` builds the footer, described below.

**[Hacker theme](https://github.com/pages-themes/hacker)** supplies the look. It is loaded with **[jekyll-remote-theme](https://github.com/benbalter/jekyll-remote-theme)** (`remote_theme: pages-themes/hacker@v0.2.0`), which downloads the theme from GitHub at build time; the `@v0.2.0` pins the version. The theme provides a single layout, `default`, so every post uses `layout: default`. I copied that layout into `_layouts/default.html` and made two changes: the header button links to my GitHub profile (`site.github.owner_url`) instead of this repo, and posts include the footer. The file's header comment records this, because a theme upgrade means re-copying and re-applying both changes.

**[jekyll-github-metadata](https://github.com/jekyll/github-metadata)** (included in `github-pages`) provides the `site.github.*` values used above. Locally it calls the GitHub API, so the preview sets `JEKYLL_GITHUB_TOKEN` from `gh auth token`; without it the build prints a warning.

**[jekyll-feed](https://github.com/jekyll/jekyll-feed)** generates `/feed.xml`, and **[jekyll-seo-tag](https://github.com/jekyll/jekyll-seo-tag)** is enabled for page metadata. No other plugins or JavaScript.

### The post footer

`post-footer.html` is included from the layout only when `page.collection == "posts"`, with the rendered post HTML passed in as `content`. It does three things:
1. Prints a self-link, `page.url | absolute_url`.
2. Collects repo links: the `repo` front-matter field, plus every occurrence of `https://github.com/<owner>/` in the body. The body is split on that owner URL (`split`, then `offset: 1` to skip the text before the first match). Each chunk is cut at the first of `"`, `<`, `/`, `#`, `?`, space, `)`, `,`, `;`, `'` with a chain of `split | first`, then a trailing `.` or `.git` is stripped.
3. De-duplicates with `uniq` and prints "Repo:" or "Repos:" depending on the count.

The owner comes from `site.github.owner_url`, so only my repos are picked up. Linking other people's repos in a post does nothing to the footer. Limitation: parsing URLs out of rendered HTML with `split` filters is fragile. It works for plain links in my own posts, but a repo name followed by an unusual character would be cut wrong; a front-matter list of repos would be sturdier, at the price of listing each repo twice.

### Local preview

`systemd/markov-blog-preview.service` is a [systemd user unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) that runs `bundle exec jekyll serve --host 127.0.0.1 --port 4000`. `jekyll serve` watches the files and rebuilds on save. The unit runs through `sh -c` so the token is set only for that process (`$$` is systemd's escape for a literal `$`), and uses `Restart=on-failure`. Gems are installed per project with [Bundler](https://bundler.io/) into `vendor/bundle`, which is git-ignored. On 2026-12-17 `bundle` failed with a version mismatch (running 4.0.2, installed spec 4.0.3): an old root `gem update --system` had left an unpackaged RubyGems/Bundler 4.0.2 in the system Ruby's `site_ruby` directory, shadowing the Arch package. Removing the orphans fixed it on 2026-12-18.

### Post workflow

A template (`_templates/project-recap.md`; the underscore keeps Jekyll from publishing it) holds the front matter (`layout`, `title`, `date`, `tags`, optional `repo`) and the section skeleton. Two small bash scripts and a Claude Code skill, `blog-wrapup`, create the file from it and draft the text from a project's README, notes and git history. They live outside this repo, so I'm not linking them. The skill writes the draft and stops; I review before any commit or push.

## What I learned or would change

User-defined templates, directives and skills that turned out problematic or ill-defined while doing this, that are still open, with the suggested change:

1. **Tool location changed in the global rules, not in the files that cite it.** In `~/.claude` (the repo holding `~/.claude/CLAUDE.md`), commit `76a5a52` (2026-12-18 04:48) changed "Tools meant for general use" from `~/.local/bin/claude` to `~/coding/claude/bin`, and `7f1494c` (05:01) dropped the "ask before adding or changing anything there" line, whose reason was that the old folder is inside `~/.local`. `~/.local/bin/claude` is now only a symlink to `~/coding/claude/bin`, and PATH lists `~/coding/claude/bin`. Still on the old path:
   - `~/coding/claude/PROJECT-TEMPLATE.md`, wrapup step 3: "Symlink each into `~/coding/claude/bin`, which is on PATH as `~/.local/bin/claude`." The two paths are now the same folder, and the second no longer says why it is mentioned.
   - `~/coding/claude/markov177.github.io/KICKOFF.md`, phase 2: scripts "exposed on PATH via symlinks in `~/.local/bin/claude/`".
   - `~/.claude/skills/session-id-list/SKILL.md`, line 8: "on PATH via `~/.local/bin/claude`".

   All three still work through the symlink, so nothing breaks, but they disagree with the rule. Change: replace the old path with `~/coding/claude/bin` in each, and when a rule moves, grep the templates and skills for the old path in the same commit.
2. **Group files aren't versioned, probably a symptom of the repo's scope.** The kickoff template puts a group-of-one note beside its project (`~/coding/claude/<name>.md`; here `~/coding/claude/skills/blog-wrapup.md`), but `~/coding/claude/.gitignore` is an allow-list (`/*`, then `!/CLAUDE.md`, `!/PROJECT-TEMPLATE.md`, `!/DIRECTIVES.md`, `!/tools/`), so such notes are ignored and have no history. The repo at `~/coding/claude` holds both skills (`skills/code-ask`, `skills/code-project`, `skills/blog-wrapup`, each its own repo) and projects, and each treats `<name>.md` files differently. Change: a separate session re-evaluates what `~/coding/claude` is for and where group files belong. Not decided here.
3. **Unpredictable commit behaviour.** The rules on when to commit are spread over several files and don't line up: `~/.claude/CLAUDE.md` "Git" (commit your own work without asking, rules-file edits included; push needs a yes), `~/coding/claude/PROJECT-TEMPLATE.md` wrapup (asking for a wrapup is the yes for commits; step 4 leaves the tree clean), `~/.claude/skills/wrapup/SKILL.md` (invoking it is the yes for commit steps), `~/coding/claude/markov177.github.io/CLAUDE.md` ("commit in small steps", but the skill "never commits"), and `~/coding/claude/skills/blog-wrapup/SKILL.md` ("do not commit or push"). Here they only held together because I treated the skill and the session as different actors: the session committed template edits in the blog repo, and the draft stayed uncommitted. Change: a separate session lists every rule governing when to commit and resolves them into one consistent set.
4. **Acceptance test vs "user-invoked only".** The brief (`~/coding/claude/skills/blog-wrapup/KICKOFF.md`) says "Done when: running the skill on the blog project" and says nothing on who invokes it. My first `SKILL.md` (commit `97e2c15`) carried `disable-model-invocation: true`, which I copied from the `kickoff` and `wrapup` skills (`~/.claude/skills/*/SKILL.md`, line 4). Nothing in the brief or the rules required it: the only related text is `~/coding/claude/PROJECT-TEMPLATE.md` line 4, "Both processes run only when the user asks", which covers `/kickoff` and `/wrapup` only. With the flag, the skill isn't in a session's skill list and only a line the user types starts it, so a session can't run its own acceptance test. I didn't check the flag against the "done when" until after building the skill. What I ran was its steps by hand. Options: (a) keep the flag, which matches "offer only, don't run unasked" in the wrapup step, and reword "done when" to "the user runs `/blog-wrapup` on a finished project"; or (b) drop the flag, so sessions can run it and test it, relying on that wrapup rule alone. Leaning (a), since the skill writes into the blog repo; the real test is then one `/blog-wrapup` run by the user.

## Status and links

In use; the first real recap posts are still to come. Source: https://github.com/markov177/markov177.github.io
