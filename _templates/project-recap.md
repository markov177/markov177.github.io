---
layout: default
title: "Project name"
date: YYYY-MM-DD
tags: []
repo: ""   # optional: main link to the code (any host); shown in the footer
---

<!--
Copy this file to _posts/YYYY-MM-DD-short-name.md and fill it in.
These posts are documentation and a timeline for myself: favor technical
detail, with each technology's role and a docs link. Delete any section that
doesn't apply.
-->

# {{ page.title }}

<p class="post-date">{{ page.date | date: "%Y-%m-%d" }}{% if page.tags.size > 0 %} · {{ page.tags | join: ", " }}{% endif %}</p>

## What it is

One or two sentences: what the project is and who or what it's for.

## Why this was made

A brief summary of the project's initial prompt or goal (e.g. the Goal in its
`KICKOFF.md`): the problem or need that started it.

Related projects: list each, linking its post if one exists with
`[title]({% post_url YYYY-MM-DD-slug %})`; otherwise just name it.

## How it works

The technical implementation: main pieces, and for each language, tool or
service, what it does in this project (files, settings) with a link to its
documentation. Explain non-obvious mechanisms well enough to rebuild them.

End each entry with *Origin:* and how it came to be used: already in place, a
pre-defined skill/MCP server/plugin, specified in the kickoff or a brief,
suggested by me, suggested or added by Claude, or came with another tool.

## What I learned or would change

Problems identified during the project that are still open or would change how
the next one is done. For each: what is wrong, where, what it caused, and the
suggested change.

First, and in the most detail: user-defined templates, directives, skills,
kickoff briefs and similar that turned out problematic or ill-defined. Fix
contradictions inside the project's own files during the project; report
discrepancies in shared rules, templates and skills (e.g. a path moved in one
rule file but not in files that cite it) with the commits, the exact old and
new values, and every file that still disagrees.

Then everything else: e.g. wrong design or tool choices, costly dead ends,
remaining limits and bugs, testing gaps, trouble with the setup or third-party
tools, how the work with Claude Code went. Solved technical problems belong in
"How it works" next to the part they concern, unless the lesson reaches further.

## Status and links

Finished, in use, abandoned, or on hold. (The footer adds a link to this post
and to every one of my GitHub repos linked in it, plus `repo` if set.)
