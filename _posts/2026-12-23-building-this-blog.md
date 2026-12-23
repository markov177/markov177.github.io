---
layout: default
title: "Building this blog"
date: 2026-12-23
tags: ["jekyll", "github-pages", "liquid", "meta"]
repo: "https://github.com/markov177/markov177.github.io"
---

# {{ page.title }}

<p class="post-date">{{ page.date | date: "%Y-%m-%d" }}{% if page.tags.size > 0 %} · {{ page.tags | join: ", " }}{% endif %}</p>

## What it is

A Jekyll site that holds recaps of my finished projects, kept as documentation and a timeline for myself. GitHub Pages builds and serves it at markov.is-a.dev from the `main` branch of https://github.com/markov177/markov177.github.io.

Timeline:
- 2026-11-05: repo created on GitHub with placeholder text and the hacker theme.
- 2026-12-13: `CNAME` added for the domain.
- 2026-12-17: the placeholder becomes a blog: Gemfile, plugins, post list, first post, recap template.
- 2026-12-18: first push of the blog; post footer and preview service added; posts redefined as my own documentation; `blog-wrapup` skill built.
- 2026-12-23: the template starts asking where each technology came from and covers all problems found, not only those with my own rules.

## Why this was made

The initial prompt's goal was to turn a placeholder repo into a Jekyll blog on GitHub Pages, so that a "wrapup" step at the end of each project could add a short recap post. That session was to cover only the blog, with the wrapup skill as phase 2.

Related projects:
- `blog-wrapup`, the phase 2 skill that drafts these posts (no post yet).

## How it works

"The brief" below is the initial prompt, saved as `KICKOFF.md`. The site was built in Claude Code with no MCP servers, plugins or pre-defined skills.

### Hosting and build

**[GitHub Pages](https://docs.github.com/en/pages)** runs Jekyll on every push to `main`, so a push is the deploy and there is no CI. The one-line `CNAME` file ties the site to its [custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site). *Origin:* already in place before the brief, which built on it.

**[Jekyll](https://jekyllrb.com/docs/)** turns Markdown files with front matter into HTML. `_posts/YYYY-MM-DD-slug.md` become posts, and `_templates/` is skipped because of its underscore. `_config.yml` sets the theme, the plugins, `url` (so feed and SEO links are absolute) and an `exclude` list that keeps files such as `README.md` and `Gemfile` off the site. *Origin:* specified in the brief; Claude added `url` and `exclude`.

**[Bundler](https://bundler.io/)** installs the gems for local builds into the git-ignored `vendor/bundle`. The `Gemfile` has three: [`github-pages`](https://github.com/github/pages-gem), which pins the versions Pages itself uses; [`webrick`](https://github.com/ruby/webrick), the web server that Ruby 3 no longer bundles; and [`faraday-retry`](https://github.com/lostisland/faraday-retry), which only silences a warning. *Origin:* the brief, except `faraday-retry`, which Claude added after the first build printed the warning.

Bundler failed at first: an old root `gem update --system` had left RubyGems and Bundler 4.0.2 in `/usr/lib/ruby/site_ruby`, ahead of the packaged 4.0.3. Putting the packaged library folder first on the load path broke the `json` gem. A folder of symlinks to just `rubygems` and `bundler` worked until I deleted the leftovers as root.

### Theme and plugins

**[Hacker theme](https://github.com/pages-themes/hacker)**, loaded by **[jekyll-remote-theme](https://github.com/benbalter/jekyll-remote-theme)** from `remote_theme: pages-themes/hacker@v0.2.0`, which downloads that tag at build time. Its only layout is `default`, so all posts use it. `_layouts/default.html` is a copy that overrides the theme's, with two changes: the header button links to my GitHub profile, and posts include the footer. *Origin:* I set the theme on 2026-11-05, and the brief kept it and added the plugin. The profile button was my request. Claude copied the layout because the theme hard-codes that button.

**[jekyll-feed](https://github.com/jekyll/jekyll-feed)** writes `/feed.xml`, and **[jekyll-seo-tag](https://github.com/jekyll/jekyll-seo-tag)** fills in page metadata where the layout calls `{% raw %}{% seo %}{% endraw %}`. *Origin:* the brief. I later asked whether RSS was still worth having; Claude recommended keeping it, as it needs no upkeep.

**[jekyll-github-metadata](https://github.com/jekyll/github-metadata)** supplies `site.github.*`, of which the site uses `owner_url` for the button and the footer. On Pages it works by itself. Locally it needs a token in `JEKYLL_GITHUB_TOKEN`, taken from the [GitHub CLI](https://cli.github.com/manual/) with `gh auth token`. *Origin:* came with the `github-pages` gem; Claude chose to use it and to get the token from `gh`.

### Post list and footer

**[Liquid](https://shopify.github.io/liquid/)** is Jekyll's template language. `index.md` loops over `site.posts`, which is already sorted newest first. `_includes/post-footer.html` builds the footer of every post:
1. The layout passes the rendered post in as `content`, if `page.collection == "posts"`.
2. The include splits `content` on `https://github.com/<owner>/` and skips the first chunk. Every other chunk starts with a repo name.
3. A chain of `split | first` cuts each chunk at the first quote, `<`, `/`, `#`, `?`, space, `)`, `,` or `;`. A trailing `.` or `.git` is removed as a suffix; a plain `remove: ".git"` also mangled `markov177.github.io`.
4. The names, plus `repo` from the front matter, go through `uniq` and are printed after a link to the post itself.

*Origin:* Liquid came with Jekyll. The brief asked for the list, and I asked for the footer on 2026-12-18; the method is Claude's.

### Local preview

A **[systemd user service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)**, `systemd/markov-blog-preview.service`, runs `jekyll serve` on port 4000 and rebuilds on save. It starts through `sh -c` so that the token is fetched at each start and never stored; `$$` in the unit passes a literal `$` to the shell. *Origin:* I suggested a user-scope service; Claude wrote the unit.

### Drafting posts

`_templates/project-recap.md` is the skeleton. The `blog-wrapup` skill collects facts with one **[Bash](https://www.gnu.org/software/bash/manual/)** script, creates the post with another, writes the draft and stops for review. *Origin:* the brief specified the template and the skill; Claude proposed the two scripts.

## What I learned or would change

### My templates, rules and skills

1. **The brief described the wrong kind of post.** `KICKOFF.md` asked for "short, human-readable" posts "at a high level". What I wanted, as I said only on 2026-12-18 after seeing a full draft, was technical documentation for myself. The template, `README.md`, `CLAUDE.md`, the first post and the skill all had to be reworded (`3834d52` here). Change: have a brief for anything that produces text state who reads it and what for.
2. **`PROJECT-TEMPLATE.md` cites a rule that no longer exists.** Commit `f6dfd07` in `~/.claude` (2026-12-23) removed the requirement that general-use tools disclose they were made with Claude Code from `~/.claude/rules/cli-tools.md`. Two files still have it:
   - `~/coding/claude/PROJECT-TEMPLATE.md`, wrapup step 3: "with the Claude Code disclosure, as `~/.claude/rules/cli-tools.md` says".
   - `~/coding/claude/legacy/skills/blog-wrapup/CLAUDE.md`, Rules: "Scripts carry the "Built with Claude Code" comment and mention it in `-h`."

   So a wrapup would still ask for the disclosure. Change: remove both mentions.
3. **The skill doesn't say when a draft gets tracked.** `~/coding/claude/legacy/skills/blog-wrapup/SKILL.md` forbids committing in this repo. I gave several rounds of feedback on the first draft before noticing it was untracked, so its early versions are lost. Change: have the skill's report point out that the draft is untracked and offer to commit it.

### Everything else

1. **The footer's parser is fragile and has no test.** It cuts a repo name wrong at any character missing from its list. Claude checked it with a throwaway post and then deleted that post. Change: keep the test post in an unpublished folder.
2. **The copied layout won't follow the theme.** Moving past `v0.2.0` means copying the layout again and redoing both changes. The pinned version makes that a deliberate step, so I'd keep it.
3. **The home page is only a list of dates and titles.** I put off reorganising it until there are enough posts to organise.

## Status and links

In use. Next: the first recap of another project, and then the home page.
