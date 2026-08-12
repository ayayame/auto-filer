# Auto Filer

A Claude skill that files loose Obsidian notes for you — reads each note, applies a tag from your taxonomy, and moves it to the right folder. Plus an opt-in audit mode that second-guesses your existing filing.

Built for the case where you want to *write notes and stop thinking about organization*.

## What it does

**File mode** (default) — say "file my notes" or "empty my inbox":

- Picks up loose notes at the vault root and in `Inbox/`
- Reads each one and applies a tag from your taxonomy
- Moves it to the matching folder
- Normalizes the filename to Title Case
- Updates any `[[wikilinks]]` broken by a rename
- Reports a table of what it did

**Audit mode** — say "audit my vault":

- Checks *every* note, including already-filed ones
- Flags mismatches between content and location
- Read-only; proposes changes and waits for approval

## Design

Two ideas do most of the work:

**Folders answer "where does this live." Tags answer "what is this about."** A note gets one folder — the one you'd look in first. Every other angle becomes a tag. This is what keeps folder count low: when a note straddles two categories, that's a tag, not a new folder.

**The tag taxonomy is a closed set.** The skill applies existing tags freely but stops and asks before inventing a new one. Without that guardrail you end up with `#cooking`, `#recipes`, and `#food/recipes` all meaning the same thing — which is usually the mess you were trying to clean up.

## Install

**As a plugin** (Claude Code / Cowork):

```
/plugin marketplace add ayayame/auto-filer
/plugin install auto-filer
```

**As a standalone skill** — copy `skills/file-obsidian-vault/SKILL.md` into your skills directory.

## Setup

Open `skills/file-obsidian-vault/SKILL.md` and edit three things:

1. **CONFIG block** — your vault's absolute path
2. **Folder structure** — replace the example tree with yours
3. **Tag taxonomy** — replace the example table with yours

The shipped values are an example, not a default. The skill is only as good as the taxonomy you give it.

If you're starting from an unstructured vault, ask Claude to read it and propose a structure first — it'll cluster by existing tags and content, and the result is usually a better starting point than designing one on a blank page.

## Notes on Obsidian behavior

Two things that cause silent damage, both handled by the skill:

- **Renaming a note outside Obsidian does not update links to it.** Any external tool that renames files must grep for `[[Old Name]]` itself.
- **`#Food` and `#food` are different tags.** Casing drift splits groups without any visible error. Normalize to lowercase.

## Pairs well with

[Auto Note Mover](https://github.com/farux/obsidian-auto-note-mover) — an Obsidian plugin that moves already-tagged notes on save. It handles the tagged majority instantly and offline; this skill handles untagged notes and the judgment calls. They don't conflict.

If you write its rules, order specific tags above general ones — `#health` matches `#health/pet`, so the nested rule must come first or it will never fire.

## License

MIT
