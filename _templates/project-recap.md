---
layout: default
title: "Project name"
date: YYYY-MM-DD
tags: []
repo: ""   # optional: main link to the code (any host); shown in the footer
---

<!--
Copy this file to _posts/YYYY-MM-DD-short-name.md and fill it in. Posts should be interesting
to someone who doesn't know the project. The sections are a starting point: rename, merge or
drop them. Problems with my own rules, templates and skills go to ~/miyo/context/notes instead.
-->

# {{ page.title }}

<p class="post-date">{{ page.date | date: "%Y-%m-%d" }}{% if page.tags.size > 0 %} · {{ page.tags | join: ", " }}{% endif %}</p>

Open with the problem, question or surprise that started it. Then one or two sentences on what
came out of it.

## The interesting part

What was surprising, hard or useful, and how it works. Show it: a command with its output, a small
example, a before and after.

## Do it yourself

Steps that let a reader, or an agent, build or use it. They work as written. Leave this out if there
is nothing to follow.

## What it can't do

Limits a reader would run into, and whether it is finished, in use or dropped. Link the repo.
(The footer adds a link to this post and to each of my GitHub repos linked in it, plus `repo` if set.)
