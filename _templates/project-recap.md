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

## What I learned or would change

User-defined templates, directives, skills, kickoff briefs and similar that
turned out problematic or ill-defined during the project. For each: what is
wrong, where, and the suggested change. List only what is still open. Fix
contradictions inside the project's own files during the project; report
discrepancies in shared rules, templates and skills (e.g. a path moved in one
rule file but not in files that cite it) with the commits, the exact old and
new values, and every file that still disagrees. Technical lessons belong in "How it
works" next to the part they concern.

## Status and links

Finished, in use, abandoned, or on hold. (The footer adds a link to this post
and to every one of my GitHub repos linked in it, plus `repo` if set.)
