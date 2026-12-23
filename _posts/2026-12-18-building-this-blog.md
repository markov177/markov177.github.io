---
layout: default
title: "Building this blog"
date: 2026-12-18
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

Each entry ends with its origin: how it came to be used here. "The brief" is this project's initial prompt, `KICKOFF.md`. The work was done in Claude Code without any MCP server, plugin or pre-defined skill, except that the second phase (`blog-wrapup`) was opened with my own `/kickoff` skill.

**[Jekyll](https://jekyllrb.com/docs/)** is the static site generator. It turns `_posts/YYYY-MM-DD-slug.md` (Markdown plus front matter) into HTML. Here it is the built-in Jekyll that GitHub Pages runs on every push, so it only has to produce the same output locally. `_config.yml` sets `url`, `title`, `description`, and an `exclude` list that keeps repo-only files (`Gemfile*`, `vendor`, `systemd`, `README.md`, `CLAUDE.md`, `KICKOFF.md`) out of the published site. *Origin:* specified in the brief. `url` and `exclude` were added by Claude.

**[GitHub Pages](https://docs.github.com/en/pages)** hosts it. Pages restricts which plugins and theme sources are allowed, which is why the `Gemfile` is just the [`github-pages`](https://pages.github.com/versions/) gem (it pins the same Jekyll and plugin versions Pages uses), plus `webrick` (needed by `jekyll serve` on Ruby 3) and `faraday-retry` (silences an Octokit warning). The custom domain is the one-line `CNAME` file ([docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)); it must not be touched or the domain detaches. *Origin:* Pages and the domain were already in place before the brief (repo 2026-11-05, `CNAME` 2026-12-13). The brief specified the `github-pages` and `webrick` gems; Claude added `faraday-retry` when the first build printed the warning, and told me afterwards.

**[Liquid](https://jekyllrb.com/docs/liquid/)** is Jekyll's template language (`{% raw %}{{ }}{% endraw %}` output, `{% raw %}{% %}{% endraw %}` logic). It is used in three places:
- `index.md` loops over `site.posts` (newest first by default) and prints date, link and title.
- Posts start with `# {% raw %}{{ page.title }}{% endraw %}` and a date line, because the theme's layout doesn't print the title.
- `_includes/post-footer.html` builds the footer, described below.

*Origin:* came with Jekyll. The brief asked for the post list; I asked for the footer on 2026-12-18, and Claude chose to build it in Liquid.

**[Hacker theme](https://github.com/pages-themes/hacker)** supplies the look. It is loaded with **[jekyll-remote-theme](https://github.com/benbalter/jekyll-remote-theme)** (`remote_theme: pages-themes/hacker@v0.2.0`), which downloads the theme from GitHub at build time; the `@v0.2.0` pins the version. The theme provides a single layout, `default`, so every post uses `layout: default`. I copied that layout into `_layouts/default.html` and made two changes: the header button links to my GitHub profile (`site.github.owner_url`) instead of this repo, and posts include the footer. The file's header comment records this, because a theme upgrade means re-copying and re-applying both changes. *Origin:* the theme was my choice, set through `remote_theme` on 2026-11-05 and kept by the brief, which also specified the jekyll-remote-theme plugin. I asked for the profile button; copying the layout was Claude's way of doing it, since the theme hard-codes that button.

**[jekyll-github-metadata](https://github.com/jekyll/github-metadata)** (included in `github-pages`) provides the `site.github.*` values used above. Locally it calls the GitHub API, so the preview sets `JEKYLL_GITHUB_TOKEN` from `gh auth token`; without it the build prints a warning. *Origin:* came with the `github-pages` gem. Claude chose to use its values for the button and footer, and to take the token from the [GitHub CLI](https://cli.github.com/manual/) (`gh`), which was already logged in.

**[jekyll-feed](https://github.com/jekyll/jekyll-feed)** generates `/feed.xml`, and **[jekyll-seo-tag](https://github.com/jekyll/jekyll-seo-tag)** is enabled for page metadata. No other plugins or JavaScript. *Origin:* both specified in the brief, which also ruled out anything further. On 2026-12-18 I questioned whether RSS was still needed; Claude recommended keeping it, since it costs no upkeep. The feed link on the home page was Claude's addition.

### The post footer

`post-footer.html` is included from the layout only when `page.collection == "posts"`, with the rendered post HTML passed in as `content`. It does three things:
1. Prints a self-link, `page.url | absolute_url`.
2. Collects repo links: the `repo` front-matter field, plus every occurrence of `https://github.com/<owner>/` in the body. The body is split on that owner URL (`split`, then `offset: 1` to skip the text before the first match). Each chunk is cut at the first of `"`, `<`, `/`, `#`, `?`, space, `)`, `,`, `;`, `'` with a chain of `split | first`, then a trailing `.` or `.git` is stripped.
3. De-duplicates with `uniq` and prints "Repo:" or "Repos:" depending on the count.

The owner comes from `site.github.owner_url`, so only my repos are picked up. Linking other people's repos in a post does nothing to the footer. The parsing has limits, listed under "What I learned or would change".

*Origin:* suggested by me (a self-link, plus links to any of my repos mentioned in the post); the method is Claude's.

### Local preview

`systemd/markov-blog-preview.service` is a [systemd user unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) that runs `bundle exec jekyll serve --host 127.0.0.1 --port 4000`. `jekyll serve` watches the files and rebuilds on save. The unit runs through `sh -c` so the token is set only for that process (`$$` is systemd's escape for a literal `$`), and uses `Restart=on-failure`. *Origin:* the brief used `jekyll serve` only for a one-off check. I asked for a preview before pushing, then suggested a user-scope systemd service for it; Claude wrote the unit.

Gems are installed per project with [Bundler](https://bundler.io/) into `vendor/bundle`, which is git-ignored. On 2026-12-17 `bundle` failed with a version mismatch (running 4.0.2, installed spec 4.0.3): an old root `gem update --system` had left an unpackaged RubyGems/Bundler 4.0.2 in the system Ruby's `site_ruby` directory, shadowing the Arch package. Removing the orphans fixed it on 2026-12-18. *Origin:* Bundler was specified in the brief and already installed.

### Post workflow

A template (`_templates/project-recap.md`; the underscore keeps Jekyll from publishing it) holds the front matter (`layout`, `title`, `date`, `tags`, optional `repo`) and the section skeleton. Two small bash scripts and a Claude Code skill, `blog-wrapup`, create the file from it and draft the text from a project's README, notes and git history. They live outside this repo, so I'm not linking them. The skill writes the draft and stops; I review before any commit or push. *Origin:* the template and the skill were specified in the brief, the skill as a second phase. Claude proposed the split into two scripts (`blog-wrapup-facts`, `blog-wrapup-new`) in the second phase's brief, after asking me about voice and length.

## What I learned or would change

As of 2026-12-23.

### Templates, directives and skills

Still open:

1. **Acceptance test vs "user-invoked only".** The skill's brief (`~/coding/claude/legacy/skills/blog-wrapup/KICKOFF.md`) says "Done when: running the skill on" the blog project, and nothing on who invokes it. The first `SKILL.md` (commit `97e2c15`) carried `disable-model-invocation: true`, which Claude copied from the `kickoff` and `wrapup` skills (`~/.claude/skills/*/SKILL.md`, line 4); neither the brief nor the rules required it. With the flag, only a line I type starts the skill, so a session can't run its own acceptance test. The conflict was noticed only after the skill was built, and its steps were run by hand instead. Options: (a) keep the flag and reword "done when" to "the user runs `/blog-wrapup` on a finished project"; or (b) drop the flag and rely on the wrapup step in `~/coding/claude/PROJECT-TEMPLATE.md`, which only offers the skill. Leaning (a), since the skill writes into the blog repo.
2. **Nothing says when a draft gets tracked.** `~/coding/claude/legacy/skills/blog-wrapup/SKILL.md` forbids committing in the blog repo. I revised this post, and through it the skill, over several rounds of feedback before noticing on 2026-12-18 that the file was untracked, so those versions have no history. Change: have the skill's final report say that the draft is untracked and offer to commit it before the first round of feedback.

Resolved since the first draft of this post, kept for the lesson:

- **Tool location changed in the global rules, not in the files that cite it.** In `~/.claude`, commit `76a5a52` (2026-12-18) moved general-use tools from `~/.local/bin/claude` to `~/coding/claude/bin`, but `~/coding/claude/PROJECT-TEMPLATE.md` and `~/.claude/skills/session-id-list/SKILL.md` kept the old path until 2026-12-22 (`3086db9` in `~/coding/claude`, `c887efe` in `~/.claude`). A symlink kept everything working, which also hid the mismatch. Lesson: when a rule moves something, grep the templates and skills for the old value in the same commit.
- **Group files weren't versioned.** The kickoff template put group notes at `~/coding/claude/<name>.md`, which the allow-list in `~/coding/claude/.gitignore` ignored. `1e0dfaf` (2026-12-18) started tracking them, and `e4a01f8` (2026-12-23) gave them a folder, `groups/`. Lesson: when a template names a place for a file, check that the repo tracks it.
- **Unpredictable commit behaviour.** The rules on when to commit were spread over the global rules, `PROJECT-TEMPLATE.md`, the `wrapup` skill, this repo's `CLAUDE.md` and the `blog-wrapup` skill, with no order of precedence. `00c595c` in `~/.claude` (2026-12-22) settled it: commit finished work without asking, unless the project's own `CLAUDE.md` says otherwise. Lesson: a rule that several files may state needs to say which one wins.

### Everything else

1. **The reader was settled too late.** The skill's brief asked for conversational posts of 400-700 words for "a technical reader who wasn't involved". Only after the first draft did I say that the posts are documentation for myself. That meant rewriting the draft and rewording the template, `README.md`, `CLAUDE.md`, the first post and the skill. Claude's questions before the brief covered voice and length, not purpose. Change: settle who a text is for, and why, in the brief, before voice and length.
2. **The footer finds repos by splitting HTML.** `_includes/post-footer.html` cuts repo names out of the rendered post with `split` filters, so a name followed by a character not in its list is cut wrong. It was tested with a throwaway post that was then deleted, so a later change can't be checked against the same cases. Change: keep that post as a test page outside the published site, or list the repos in front matter, at the price of naming each one twice.
3. **The layout is a copy.** `_layouts/default.html` doesn't follow the theme, so an upgrade means re-applying both changes by hand. Accepted for now, since the theme version is pinned.
4. **The home page is still a bare list.** `index.md` prints date and title only. I put off reorganising it until there are posts to organise.

## Status and links

In use; the first real recap posts are still to come. Source: https://github.com/markov177/markov177.github.io
