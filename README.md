# markov177.github.io

Source of <https://markov.is-a.dev>, a log of recaps of my projects, kept as
documentation and a timeline for myself. When I finish one, I add a write-up
there: what it is, why it was made, how it works (the technical details, with
each technology's role and a link to its docs), and which of my own templates
and rules turned out problematic, with a link to the code where there is any.
They are not written to interest other readers.

It's a small Jekyll site served by GitHub Pages with the
[hacker](https://github.com/pages-themes/hacker) theme. GitHub Pages builds the
site itself on every push to `main`, so there is no CI or build step to run.

## How to add a post

1. Copy the template into `_posts/`, naming the file by date and a short slug:

   ```
   cp _templates/project-recap.md _posts/2026-12-31-my-project.md
   ```

2. Fill in the front matter (`title`, `date`, `tags`, and `repo` if there is
   code to link to) and the sections. Delete any section that doesn't fit.
3. Preview it locally (below), then commit and push. It goes live a minute or
   two after the push.

Every post uses `layout: default`, the only layout the theme provides. The home
page lists posts newest first, and they also go into `/feed.xml`.
Each post ends with a footer linking to itself and to every one of my GitHub
repos it links to (plus `repo` from the front matter).

## Local preview

Needs `ruby` and `base-devel` (pacman). Gems are installed into
`vendor/bundle` (set in `.bundle/config`, which is not committed):

```
bundle config set --local path vendor/bundle
bundle install
JEKYLL_GITHUB_TOKEN="$(gh auth token)" bundle exec jekyll serve
```

Then open <http://127.0.0.1:4000>.

Or run it as a user service (`systemd/markov-blog-preview.service`, same
command, rebuilds on save):

```
systemctl --user link ~/coding/claude/legacy/markov177.github.io/systemd/markov-blog-preview.service
systemctl --user start markov-blog-preview     # stop / status / restart
journalctl --user -u markov-blog-preview -f    # build log
```

`systemctl --user enable markov-blog-preview` starts it at every login. The token is only used to look up repo
metadata for the "View on GitHub" button. Without it the site still builds
but prints a warning.

## Files

| Path | What |
|---|---|
| `_config.yml` | Site title, description, theme, plugins |
| `index.md` | Home page: the list of posts |
| `_layouts/default.html` | Copy of the theme layout: header button links the GitHub profile, posts get a footer |
| `_includes/post-footer.html` | Post footer: link to the post, and to my GitHub repos it mentions |
| `_posts/` | Posts, `YYYY-MM-DD-slug.md` |
| `_templates/project-recap.md` | Skeleton for new recap posts (not published) |
| `CNAME` | Custom domain (`markov.is-a.dev`). Don't edit |
| `Gemfile` | Local preview only; GitHub Pages ignores it |
| `systemd/markov-blog-preview.service` | User service running the local preview |
