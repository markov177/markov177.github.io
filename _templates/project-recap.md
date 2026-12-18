---
layout: default
title: "Project name"
date: YYYY-MM-DD
tags: []
repo: ""   # optional: main link to the code (any host); shown in the footer
---

<!--
Copy this file to _posts/YYYY-MM-DD-short-name.md and fill it in.
Keep it short and readable: a few paragraphs, not a changelog.
Delete any section that doesn't apply.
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

A high-level overview: main pieces, tools and languages. No step-by-step.

## What I learned or would change

User-defined templates, directives, skills, kickoff briefs and similar that
turned out problematic or ill-defined during the project. For each: what is
wrong, where, and the suggested change. Technical lessons belong in "How it
works" next to the part they concern.

## Status and links

Finished, in use, abandoned, or on hold. (The footer adds a link to this post
and to every one of my GitHub repos linked in it, plus `repo` if set.)
