---
layout: default
title: "How a .NET program detects changes to its own file"
date: 2026-12-23
tags: ["dotnet", "reverse-engineering", "integrity-check", "wine"]
---

# {{ page.title }}

<p class="post-date">{{ page.date | date: "%Y-%m-%d" }}{% if page.tags.size > 0 %} · {{ page.tags | join: ", " }}{% endif %}</p>

## What it is

An investigation of a self-check: code in a program that notices when the program's own file was changed, and stops it. I found it in [Extreme Injector](https://github.com/master131/extremeinjector), a .NET tool for loading DLLs into other processes. This post records how the check works, how it can be disabled, and what got in the way of studying it.

Timeline, all on 2026-12-23 (EST):
- 11:46: first deobfuscation with de4dotEx.
- 12:15: the deobfuscated exe runs in a sandboxed Wine.
- 12:59: the check decoded and documented; a second de4dotEx bug found.
- 13:19: a brief for a follow-up project, rewritten at 14:59.

## Why this was made

I noticed that the program crashed if a single byte of its file was changed, and wanted to know how. I hadn't said so at the start. My first prompt was only to run de4dotEx on the exe, and my kickoff task was to run the result in Wine.

Related projects, neither with a post yet:
- `self-check-mwe`: a minimal example of the same check, in several languages. Not started.
- `de4dotEx`: my local clone of the [deobfuscator](https://github.com/GDATAAdvancedAnalytics/de4dotEx), which now has fixes for the two bugs found here.

## How it works

### The self-check

The program keeps a checksum of its own file inside that file:

1. The module initializer, `<Module>..cctor`, runs before any other code in the exe and calls the check.
2. The check opens the program's own file and finds a 4-byte slot: the `LoaderFlags` field of the [PE optional header](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format), at offset 88 for PE32 or 104 for PE32+. Nothing uses that field, so it is normally 0 and safe to fill.
3. It hashes every byte of the file except the slot with SHA-512, then adds up the hash as 16 little-endian 32-bit integers, ignoring overflow.
4. If the slot is 0 or differs from the sum, it throws. It also throws if a .NET debugger is attached or one of the variables `COR_PROFILER` and `COR_ENABLE_PROFILING` is set.
5. A bare `catch` around all of this calls [`Environment.FailFast(null)`](https://learn.microsoft.com/en-us/dotnet/api/system.environment.failfast), which ends the process at once. Any error is fatal, not only a mismatch, and it looks like a crash.

Leaving the slot out of the hash is what makes it possible: a file can't contain a checksum of itself otherwise. The value has to be written after the build. The program has code for that too: "Start in Secure Mode" saves an altered copy of itself, stores a new checksum in it and starts it.

This detects changes but isn't security. Anyone who knows the formula can store a new checksum.

### How it was hidden

A decompiler shows steps 1 and 5, but not the check in between. That is stored in an embedded resource as an LZMA stream of serialized method bodies, with integers XORed with `0x28B4E8A0` and bytes with 60. At run time a loader turns it into a [`DynamicMethod`](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.dynamicmethod). The loader itself can be read, so its format could be rebuilt in a script that prints the hidden method without running it.

The loader looks up its helper methods by fixed metadata tokens. Deobfuscating renumbers the methods, so the loader fails with an `InvalidCastException` before the checksum is even read. de4dotEx also resets the slot to 0. A deobfuscated copy can therefore never pass.

### Disabling it

| method | on the original | on a deobfuscated copy |
|---|---|---|
| replace the `FailFast` call with `nop`s (what I did by hand in dnSpy) | works | works |
| remove the call to the check from `<Module>..cctor` (what Claude did) | works | works |
| store a new checksum | works | can't work |

The first lets the check run and fail with no effect. The second never runs it. This was tested with one bit flipped in four places (DOS stub, PE timestamp, version text, last byte): each flip stopped the original, and none stopped a copy patched the first way.

### The second crash

A deobfuscated copy with the check disabled still crashed, with `ArgumentException: Empty path name is not legal`. I had put that down to de4dotEx damaging an exception handler when run on an already patched file, and had called it a Wine crash, although I saw the same on real Windows. It was a de4dotEx bug, and the order of the steps made no difference:

- **Array sizes.** de4dotEx's emulator treated an array size it didn't know as 0, so `buffer.Length` in the program became `0`. That broke the program's own string decrypter, every string came out empty, and saving `settings.xml` became creating a file with no name.
- **Deleted methods.** A second bug: its method lookup skipped "privatescope" methods in generic classes, so it deleted helpers that 31 calls still used. The error it logged for this looked like a decoy left by the obfuscator, and I had dismissed it as one.

Each fix is two lines, committed in my clone as `1fe769f2` and `38072cb4`.

### Tools

**[de4dotEx](https://github.com/GDATAAdvancedAnalytics/de4dotEx)** removed the two layers of obfuscation, ConfuserEx (`-p crx`) and then SmartAssembly (`-p sa`). *Origin:* my first prompt, through its MCP server, which I had set up the same day. The later rebuilds call its command line from `build.sh`.

**[dnSpy](https://github.com/dnSpy/dnSpy)** is where I found the check and patched it by hand. *Origin:* my own choice; Claude worked from my write-up of it.

**[ILSpy](https://github.com/icsharpcode/ILSpy)**, as `ilspycmd`, decompiled each version to C#, so that two builds could be compared with `diff`. That showed how much the array bug had damaged. *Origin:* already installed; Claude's choice.

**[dnlib](https://github.com/0xd4d/dnlib)** reads and writes .NET files. `iltool`, a small C# program, uses it to print IL that other tools fail on, list calls to missing methods and remove the call to the check. *Origin:* dnlib came with de4dotEx; Claude wrote `iltool`.

**[Python](https://docs.python.org/3/)** has two scripts. `checkdump.py` decodes the hidden method, and `selfcheck_variants.py` makes the test copies: flipped bits, patches and new checksums. *Origin:* Claude's choice.

**[Wine](https://www.winehq.org/)** ran everything. Wine Mono is enough for the deobfuscated exe. The original crashes it, so comparing the two needed .NET Framework 4.8, installed with [winetricks](https://github.com/Winetricks/winetricks). *Origin:* I asked for Wine at the kickoff; Claude added .NET 4.8 for the tests.

**[bubblewrap](https://github.com/containers/bubblewrap)** is the sandbox in `run.sh`: no network, a hidden home folder and a writable Wine prefix. Three things weren't obvious. Wine segfaults if its output goes to a file that isn't visible in the sandbox, so `run.sh` pipes it through `cat`. It needs `/dev/ntsync`. And X11 fails unless the IPC namespace is shared. *Origin:* Claude suggested it at the kickoff because the exe hadn't been checked for malware; I chose the version without network.

**[Mono](https://www.mono-project.com/docs/)** and **[llvm-mingw](https://github.com/mstorsjo/llvm-mingw)** compiled the test helpers. `callcheck.cs` calls the hidden check directly and prints the exception that the program swallows. `uidrive.c` clicks buttons from inside Wine, so my mouse stayed free. *Origin:* already installed; Claude's choice.

Besides the de4dotEx MCP server, Claude used the REA MCP server once, to read the exe's metadata, and the `orca-cli` skill to move the session into its own project. My `kickoff`, `wrapup` and `blog-wrapup` skills framed the work.

## What I learned or would change

### My templates, rules and skills

1. **The kickoff never asked why.** `PROJECT-TEMPLATE.md` says that a brief states "what the user wants and why", but step 2 of its kickoff asks only for the tasks and what "done" looks like. The brief here, which Claude wrote from my first prompts, had no reason in it, and I wasn't asked for one. The project was treated as "get Extreme Injector running", the self-check was one bug among three, and the brief for the follow-up had to be rewritten after the wrapup. Change: have step 2 ask for the reason when the brief lacks it.
2. **`cli-tools.md` doesn't cover tools made along the way.** Claude wrote `iltool` for its own work and then used the name in replies as if I knew it. I looked for it and found nothing. "Tools meant for general use" in `~/.claude/rules/cli-tools.md` says where a general tool is linked, but not who decides that a tool is general, or that I should be told about a new one. Commit `f6dfd07` (2026-12-23) had also removed the only sentence on the other kind: "Files used only inside a project don't need this." The file's opening line, "For every command-line tool written for me", probably did apply, and `iltool` has neither the `help` command nor the completion it asks for. Change: say whether helper tools count, and require a new tool to be introduced with its purpose and location. I've passed this to the session that looks after those rules.
3. **Group notes have two homes and no rule for a mixed group.** `PROJECT-TEMPLATE.md` and the workspace's `CLAUDE.md` put them in `~/coding/claude/groups/<group>.md`, or in `legacy/<group>/README.md` for a legacy group. The group `re` now has both kinds of project. The kickoff looked in `groups/`, which doesn't exist, and never read `legacy/re/README.md`, which says that the Windows 11 VM is a better test bed than Wine. Change: name one place per group, whatever the type of its projects.
4. **A project sits where the rules say none should.** Projects belong in `$CLAUDE_PROJECTS/<name>`, but de4dotEx was cloned to `projects/re/de4dotEx`, so `proj check` reports `projects/re` as unregistered. Change: move and register it, or allow group folders.

`PROJECT-TEMPLATE.md` also still asks for the Claude Code disclosure that `f6dfd07` removed. That is described in [Building this blog]({% post_url 2026-12-23-building-this-blog %}).

### Everything else

1. **A fix was reported as complete when it wasn't.** Claude repaired one call to a deleted method, on the strength of a test that would have flagged any call into a generic class, and said the problem was fixed. 30 more were still broken. That came out only when it checked my claim that the error was a decoy. Lesson: try a detector on a file known to be good before trusting it. This one flagged 213 calls in the untouched original.
2. **A plausible explanation isn't a tested one.** My theory about the exception handler fitted the symptoms, and so did Claude's first, incomplete list of causes. Building each variant and running it settled in minutes what reading hadn't.
3. **Nothing was measured on real Windows.** I saw both crashes there, but the tests ran only in Wine.
4. **Parts are untested:** the debugger and profiler checks, which were only read from the code, and secure mode, injecting and downloads in the fixed exe.
5. **The exe was never checked** for malware or compared with an official release. Its checksum shows only that it hasn't changed since it was protected.

## Status and links

Finished. The project's repo is local only, and I haven't sent the two fixes to de4dotEx's maintainers. Next is `self-check-mwe`, which reproduces the check itself.
