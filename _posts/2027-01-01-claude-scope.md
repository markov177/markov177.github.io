---
layout: default
title: "The command that vanished: what does Claude Code really load?"
date: 2027-01-01
tags: ["claude-code", "cli", "python"]
repo: "https://github.com/markov177/claude-scope"
---

# {{ page.title }}

<p class="post-date">{{ page.date | date: "%Y-%m-%d" }}{% if page.tags.size > 0 %} · {{ page.tags | join: ", " }}{% endif %}</p>

I start every project in [Claude Code](https://code.claude.com/docs/en/overview) with `/kickoff`, a small skill of mine. In a brand-new project folder, it didn't exist. In my other projects it worked. The new folder held one text file and no settings at all.

The cause was a settings file two folders up, in a place I wasn't working in. Finding that out by hand was tedious enough that there is now a tool for it, [claude-scope](https://github.com/markov177/claude-scope):

```
$ claude-scope why kickoff work/new-project
kickoff  skill
  value       off
  decided by  local    work/.claude/settings.local.json
  defined in  ~/.claude/skills/kickoff
```

Then I ran `git init` in the new folder, changed nothing else, and asked again:

```
  value       on
  decided by  default  Claude Code's own
```

## Why `git init` brings a command back

Claude Code keeps your personal project settings, `settings.local.json`, at the root of the *git repository*, not in the folder you start in. My new folder had no repository of its own, but it sat inside a bigger one. So it got the bigger one's settings, and those turned `/kickoff` off. With its own `.git`, the folder is its own project.

That makes sense once you know it. The trouble is that every kind of configuration has its own rule:

| what | where Claude Code looks |
|---|---|
| `settings.local.json` | the repository's root, even from a subfolder or a worktree |
| `settings.json` of the project | only the folder you start in, **not** the root above it |
| skills, commands, agents | every folder up to the repository's root |
| `CLAUDE.md` | every folder above you, past the root |
| `.mcp.json` | the same, past the root and even past your home folder |

The second row catches people out: start in a subfolder, and the settings your team committed at the root don't apply. The last one surprised me most. An `.mcp.json` forgotten in your home folder offers its servers to every project below it.

## Asking Claude Code itself

The documentation covers only part of this, so how do you check the rest? You can ask Claude Code what it loaded, without using the API or your own config:

```bash
CLAUDE_CONFIG_DIR=$(mktemp -d) ANTHROPIC_API_KEY=sk-ant-fake CLAUDE_CODE_MAX_RETRIES=0 \
claude -p hi --no-session-persistence --output-format stream-json --verbose --max-turns 1 \
  --settings '{"disableAllHooks": true, "env": {"ANTHROPIC_BASE_URL": "http://127.0.0.1:9"}}' \
  </dev/null | grep -m1 '"subtype":"init"' | jq '{skills, plugins, agents, mcp_servers, output_style}'
```

The key is fake and nothing listens on that address, so the request fails. But the session has already printed what it loaded.

Instruction files such as `CLAUDE.md` aren't in that list. For those there is a better trick: put a different marker in each file, start a small web server that pretends to be the API, and see which markers arrive in the request.

Both ended up as tests. They compare what claude-scope says with what real sessions load, so if an update of Claude Code changes a rule, a test fails.

## Let Claude answer it

The tool is also a skill, so I can ask in words:

```bash
claude "/scope why is pinky off here?"
claude "/scope suggest"
```

The second reads the project's README and suggests what to turn on and off, with a reason for each. To install both parts:

```bash
git clone https://github.com/markov177/claude-scope && cd claude-scope
mkdir -p ~/.local/bin ~/.claude/skills
ln -s "$PWD/claude_scope.py" ~/.local/bin/claude-scope   # any folder on PATH
ln -s "$PWD/skill" ~/.claude/skills/scope
```

It needs Python 3.13 and nothing else.

## Build a skill like it

The pattern works for anything where Claude would otherwise guess. If you are an agent reading this to build one, these are the steps.

**1. Put the facts in a command.** Claude shouldn't work out from memory which file wins. Write a program that knows, with a short report for reading and `--json` for choosing from. Claude sees everything it prints, so print the names of things that can hold secrets, never the values. The list of plugins that Claude Code prints as JSON, for example, includes the access tokens of their servers.

**2. Write the skill around it.** It is one file, `~/.claude/skills/NAME/SKILL.md`:

```yaml
---
name: scope
description: Answer questions about what Claude Code loads in a folder and which settings file decides it, or suggest settings for a project. Use when the user types /scope, or asks why something is on, off or missing.
argument-hint: '[question | suggest]'
allowed-tools: Bash(claude-scope list), Bash(claude-scope list *), Bash(claude-scope why *), Bash(claude-scope check *)
---
```

The `description` is how Claude knows when to use it without being told, so name the situations. `allowed-tools` lets the reading commands run without asking; leave out the ones that write.

**3. Give it the present state.** In the text, `$ARGUMENTS` becomes what you typed. A command in backticks with an exclamation mark in front runs before Claude reads the skill, and its output takes its place. Mine runs `claude-scope list`, so most answers need no further step. If that command fails, the skill doesn't load, so pick one that doesn't.

**4. Let it suggest, and decide yourself.** Mine writes its suggestions, each with a reason, to a file that Claude Code ignores:

```json
{
  "settings": {"deniedMcpServers": [{"serverName": "rea"}]},
  "reasons": {"rea": "no reverse engineering in this project"}
}
```

`claude-scope check` shows them next to their reasons, and only what I accept becomes a setting. Unknown names are refused, which catches the ones Claude makes up.

**5. Test it in a new session.** The conversation that wrote the skill knows too much. In a fresh one, mine confidently gave me a command that didn't work, because a skill and a plugin had the same name. One more sentence in the skill fixed it.

The complete skill is [one page long](https://github.com/markov177/claude-scope/blob/master/skill/SKILL.md).

## What it can't tell you

Skills and plugins synced from a claude.ai account only load when you are signed in, so the tests don't cover them. Settings managed by a company follow the documentation, untested. I checked everything else with Claude Code 2.1.358 on Linux.

And if one of your commands ever vanishes: look for a `.git` two folders up.
