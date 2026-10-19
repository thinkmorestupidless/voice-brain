# The workspace file

`CLAUDE.md` in this directory is meant to live one level above the checkouts, not in any
repository. Claude Code loads a `CLAUDE.md` from every directory above the one it starts in, so a
session started in `voice` or `voice-website` gets the brain's always-on files without the repo
having to import them.

## Install

```bash
cd ~/Documents/projects/thinkmorestupidless     # or wherever the checkouts are siblings
git clone git@github.com:thinkmorestupidless/voice-brain.git
cp voice-brain/workspace/CLAUDE.md CLAUDE.md
```

Then clone `voice` and `voice-website` beside it. The file's imports are relative to its own
location, so the directory name of the brain must stay `voice-brain`.

## When the directory also holds the ankka family

The same directory may hold `ankka-brain` and its workspace file, since `voice` runs on ankka and
the platform's checkouts are useful beside it. Claude Code loads one `CLAUDE.md` per directory, so
append this file's contents to the existing one rather than replacing it. Each brain's text says
to ignore it when the task is not in its repos, so a session in `ankka` costs nothing from this
one and the other way round. Keep the imports relative: `@voice-brain/...` and `@ankka-brain/...`
both resolve from the same place.

## What to expect

- The first session in each repo asks once to approve "external imports", because the workspace
  file imports from `voice-brain/`, which is outside that repo. Approve them. In non-interactive
  runs (`claude -p`) those imports are skipped without an error.
- `/context` lists the memory files loaded; the brain's files should appear under the workspace
  `CLAUDE.md`.
- To silence the file for an unrelated repo in the same directory, add its path to
  `claudeMdExcludes` in that repo's `.claude/settings.local.json`.

## Keeping it current

The file is a copy, so a change here does not reach installed copies. Keep it to imports and a few
lines, so that it rarely changes; everything that changes lives in the brain's files it imports.
