---
name: file-obsidian-vault
description: File loose notes in an Obsidian vault — auto-tag untagged notes and move them into the right folder. Also runs a full-vault audit on request. Use when the user says "file my notes", "sort my vault", "clean up my Obsidian", "empty my inbox", "audit my vault", or asks where a new note should go.
---

# File Obsidian Vault

Sorts loose notes in an Obsidian vault into an established folder structure, applies tags automatically, and files everything away.

The goal is that the user writes notes without thinking about organization. Do the work — don't hand it back as a to-do list.

> **Setup required.** Fill in the CONFIG block below with your vault path, folder structure, and tag taxonomy before first use. The values shipped here are an example; replace them.

## CONFIG

```yaml
vault_path: "<ABSOLUTE PATH TO YOUR VAULT>"
dashboard_note: "Start Here.md"   # a root note the skill keeps updated; set to null to disable
inbox_folder: "Inbox"
attachments_folder: "Attachments"
```

If file tools can't reach the vault, request access to `vault_path` first. If you have a sandboxed shell, note that the mount path there usually differs from the host path — check before scripting.

## Two modes

**FILE mode (default).** Triggered by "file my notes", "sort my vault", "clean up my Obsidian", "empty my inbox". Scope:

- every `.md` at the vault root except the dashboard note
- everything in the inbox folder
- untagged notes anywhere in the vault — tag them **in place**, do not move them

A note already sitting in a folder *with* a tag is left alone. If the user deliberately filed it there, that's a decision — don't second-guess it.

**AUDIT mode.** Triggered *only* by an explicit request: "audit my vault", "check my filing", "is everything in the right place". Scope: every note, including already-filed ones. For each, ask whether its folder and tag still match its content.

Audit mode is **read-only by default**. Report findings as a table — note, current location, suggested location, why — and let the user pick which to apply. Only start moving after they say so. Never silently re-file in audit mode; the whole point is that these are second-guesses of decisions the user may have made deliberately.

Keep audit output short. Report only genuine mismatches — "this is fine" rows are noise. Finish with a one-line count of how many were checked and how many looked right.

## Core principle

**Folders answer "where does this live." Tags answer "what is this about."**

A note gets exactly one folder — the one the user would *look in first*. Every other angle becomes a tag. Never create a new top-level folder to resolve an overlap; use a tag instead.

The tell that a vault has too many folders is when notes plausibly belong in two of them. For a few hundred notes, five to eight top-level folders is the right range. A folder holding two notes usually hasn't earned its place — fold it into a broader one and let a tag carry the distinction.

## Folder structure

Replace this with your own. Keep the shape: broad top-level folders, at most one level of nesting.

```
Health/              own health, workouts, doctors, medical research
  Pets/              vet notes, medications, pet health
Family/              household planning, shopping, logistics
Food/                food notes that aren't a recipe or a plan
  Recipes/           an actual dish with ingredients and steps
  Meal Prep/         batch cooking, prep systems
  Holidays/          holiday menus — reused annually, do NOT archive
Home/                household projects, maintenance
  Renovation/        rooms, budgets, contractors
  Tech/              home network, servers, smart home
Work/                career notes, projects, reviews
  Learning/          courses, articles being studied
  Projects/          active work projects
Creative/            writing, music, side project ideas
Life Admin/          admin that doesn't fit elsewhere
  Finance/           investments, accounts, budgeting
  Travel/            trip planning
Inbox/               raw, unprocessed thinking — sweep this out regularly
Attachments/         images and PDFs only; never put notes here
```

## Tag taxonomy — treat this as a closed set

All tags lowercase, nested with `/`. **Obsidian treats `#Food` and `#food` as different tags**, so casing drift silently splits what should be one group. Normalize aggressively.

| Tag | Nesting | Folder it implies |
|---|---|---|
| `#health` | `/physical` `/mental` `/food` | `Health/` |
| `#health/pet` | — | `Health/Pets/` |
| `#family` | `/planning` | `Family/` |
| `#food` | `/recipes` `/mealprep` `/holiday` | `Food/` and subfolders |
| `#home` | `/upstairs` `/downstairs` `/outside` `/cleaning` | `Home/` |
| `#career` | `/development` `/learning` | `Work/` |
| `#creative` | `/writing` `/music` | `Creative/` |
| `#finance` | — | `Life Admin/Finance/` |
| `#travel` | `/usa` `/asia` | `Life Admin/Travel/` |
| `#article` | — | modifier — anything clipped from an external source |
| `#braindump` | — | `Inbox/` — raw unprocessed thinking |
| `#.pinned` | — | modifier — surface on the dashboard |

Folder and tag names don't have to match (`Work/` pairing with `#career/*` is fine). Where they diverge intentionally, record it here so the divergence doesn't get "fixed" later.

## Auto-tagging

In FILE mode, apply tags automatically. Don't ask permission for the routine case.

**Apply without asking** when the note maps onto a tag already in the table. Most notes do. Add one primary tag, plus `#article` if it's clipped from elsewhere, plus a secondary tag if the note genuinely spans two areas.

**Stop and ask** only when:

- The note would need a **new tag** not in the table. Propose it, explain where it fits, and wait. Adding to the taxonomy is the user's call — unchecked sprawl is the problem this skill exists to prevent.
- The note plausibly belongs in **two folders with no clear primary**. Tagging is safe to guess at; moving is not.

**Where to put the tag.** Match whatever convention the vault already uses. If it uses bare inline tags, put the tag on its own line directly after the `# H1` heading, or on line 1 if there's no heading. If it uses YAML frontmatter, add to the `tags:` array. Don't mix conventions.

Watch for malformed frontmatter from importers — a bare `#tag` wrapped in `---` fences is not valid YAML. Unwrap it when you're already editing the note.

## Procedure

1. **Back up first.** Zip the vault (excluding `.obsidian/`) somewhere outside it. Never skip this — moves and renames are hard to reverse by hand. Skippable in audit mode until the user approves changes.

2. **Gather notes in scope** per the mode section above.

3. **Read each one.** An existing tag usually decides the folder outright. If untagged, read the body and judge from content, then tag it.

4. **File it.** When a note fits two folders, pick where the user would look first and tag the other angle. Record each judgment call in this file so the skill gets more consistent over time — a short list of worked examples is worth more than another paragraph of rules.

5. **Normalize the filename.** Title Case. Expand mangled names — importers strip punctuation, producing artifacts like a trailing `D` from a `:D` emoticon, or run-together words from a stripped slash. Date-stamped notes use `YYYY-MM-DD`.

6. **Update wikilinks.** After any rename, grep the whole vault for `[[Old Name]]` and update. **Obsidian does not fix links for renames made outside the app** — this step is not optional.

7. **Update the dashboard note** with anything worth surfacing.

8. **Verify before reporting.** Confirm:
   - note count before == note count after
   - every `[[wikilink]]` resolves to a real note
   - every relative markdown link (`](file.png)`) resolves to a real file
   - no attachment is orphaned

9. **Report as a table** — note, folder it went to, tag applied. Keep it scannable so a wrong call is obvious at a glance. List anything skipped and why. If the user corrects a call, offer to update this file so the correction sticks.

## Rules

- **Never archive recurring notes.** Holiday menus and annual plans get reused; they stay filed by category, not moved to an archive.
- **Never delete a note.** Flag candidates and ask.
- **Never invent a tag** outside the taxonomy table without asking.
- **Never move an already-filed note without approval.** That's audit mode, and audit mode proposes before it acts.
- Attachments referenced by relative markdown links need vault-root-relative paths (`Attachments/image.png`) once the note and image end up in different folders.
- If deleting fails with a permissions error in a sandboxed environment, request delete permission rather than reporting it as impossible.

## Known state

Track intentional oddities here so they don't get re-reported as errors on every run — deliberate placeholder wikilinks to notes that were never written, folder/tag mismatches that are on purpose, notes that look misfiled but aren't.

## Complementary tooling

The Obsidian community plugin **[Auto Note Mover](https://github.com/farux/obsidian-auto-note-mover)** moves already-tagged notes automatically on create, edit, or rename. It handles the tagged majority instantly and offline; this skill exists for untagged notes and the judgment calls.

If writing its rules, **order specific tags above general ones** — `#health` matches `#health/pet` in Obsidian, so the nested rule must come first or it will never fire.
