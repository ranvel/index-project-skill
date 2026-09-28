---
name: index-project
description: Create and maintain a project-index.md — a master map of a codebase that lets any AI assistant orient itself instantly via get_project_index instead of crawling the filesystem. Use this skill whenever the user asks to build, generate, populate, refresh, or update a project index, or to "map" or "document the structure of" a project; whenever you connect to an unfamiliar project (for example through the claude-bridge MCP tools) and its index is missing or stale; and whenever you create, move, rename, or delete files in a project that already has a project-index.md, so the index stays current. Trigger this even if the user never says the word "index" but wants you to understand, summarize, or document a project's layout.
---

# Index Project

## What this produces

A single file, `project-index.md`, at the **project root**. It is a master map of
the codebase: a table of contents that pairs every meaningful file with a one-line
description, grouped by directory. Any AI assistant can read it in one call
(`get_project_index`) and instantly know where things live — instead of crawling
the filesystem directory by directory and guessing.

Think of it as a map, not documentation. One line per file, ~10 words each.

## Why it matters

Without an index, orienting in an unfamiliar project means recursive
`list_directory` calls and opening files to find out what they are — slow, and it
burns context. With an index, "where is the auth layer?" is an instant lookup. It
also helps in non-tool contexts (web chat, code review): paste the index and the
structure is legible immediately.

## A constraint you must handle: writing the file

The index lives at the **project root**, but how you can write it depends on the
tools available to you. Detect your situation before you start, because it changes
the final step:

- **You have direct write access to the project root** (e.g. you're in Claude Code
  with filesystem tools, or you have a generic file-write tool): write
  `project-index.md` to the root directly. Easy path.
- **You only have the claude-bridge MCP tools**: its project tools
  (`read_file`, `list_directory`, `search_files`, `get_project_index`) are
  **read-only**, and its write tools (`write_doc`, `update_doc`) are scoped to
  `docs/`, *not* the root. So you **cannot write the index yourself.** Do the full
  exploration, generate the complete file content, then present it to the user and
  ask them to save it as `project-index.md` at the project root. Do **not** write
  it into `docs/` as a workaround — `get_project_index` only reads the root, so an
  index in `docs/` is invisible and worse than none.

When unsure which you have, try a tiny probe (attempt a root-level write of a
scratch file, or just reason from your tool list). Never silently put the index in
the wrong place.

## How to read the project

Use whatever read tools you have. With claude-bridge that's:

- `list_directory` (with `depth`) to walk the tree. It already skips `.git`,
  `node_modules`, build artifacts, etc., so you don't have to filter those.
- `read_file` to read the first ~30 lines of a source file — header comments, the
  primary `class`/`struct`/`module`/`function` declarations — enough to write one
  honest line about what it does.
- `search_files` when you need to confirm where something is defined.
- `get_project_index` first, always: if an index already exists, you're
  maintaining it, not rebuilding from scratch.

Don't read entire files. The header and the top declarations are enough for a
one-line description; reading more wastes context for no gain in map quality.

## The build process

1. Call `get_project_index`. If it returns a real index, switch to **maintenance
   mode** (below). If it's empty/missing, proceed to build.
2. Walk the tree from the root with `list_directory`, increasing `depth` as needed.
3. Skip everything in the **Skip rules** below.
4. For each source file worth listing, read the first ~30 lines and write a
   one-line (~10 word) description grounded in what you actually saw — not a guess
   from the filename.
5. Group entries by directory under `###` headings, following the template exactly.
6. Stamp the "Last updated" line with today's date.
7. Maintain the `> About:` line (second blockquote line, directly under the
   "Auto-maintained" line): a one-line project description ending in
   `(as of YYYY-MM-DD)`, with the date refreshed every indexing pass. The
   description must **differentiate this project from sibling checkouts and
   near-duplicates** — in the user's words where they've provided them. Tools
   like claude-bridge's `list_roots` show this line when listing projects, so
   two projects with interchangeable descriptions defeat its purpose.
8. Write the file (or hand it to the user to save — see the constraint above).

This is read-only recon. Make no code changes. Expect anywhere from ~50 to ~500
entries depending on project size; for very large trees, list the directories that
matter and don't pad the map with every trivial file.

## Template

Follow this structure exactly:

```markdown
# {PROJECT_NAME} — Project Index

> Auto-maintained by Claude. Last updated: YYYY-MM-DD
> About: {one-line project description} (as of YYYY-MM-DD)

## Project Structure

### / (Root)
- `project-index.md` — This file
- `CLAUDE.md` — Root-level AI onboarding context
- `README.md` — Project readme

### /{DIRECTORY}/
Brief description of what this directory contains.

- `{DIRECTORY}/ModuleA.ext` — One-line description
- `{DIRECTORY}/ModuleB.ext` — One-line description

### /docs/
- `docs/architecture.md` — System architecture overview
- `docs/onboarding.md` — New contributor guide
```

## Skip rules

1. **One line per file.** ~10 words. A map, not documentation.
2. **Skip generated/build output:** `.o`, `.d`, `DerivedData/`, `xcuserdata/`,
   `.build/`, `Build/`, `target/`, `dist/`, `out/`, `*.class`, `*.pyc`, etc.
3. **Skip vendored/dependency code** unless meaningfully modified (a wrapper around
   a vendored lib counts; raw vendored source doesn't).
4. **Skip standard ignores.** Treat `.gitignore` as a starting exclusion list:
   `node_modules/`, `__pycache__/`, `.venv/`, `.gradle/`, `.idea/`, `.vs/`, etc.
5. **Group by directory** with `###` headings.
6. **Always include the date** on the "Last updated" line.
7. **Never include file contents** — just paths and one-line descriptions.
8. **Always list `CLAUDE.md` files** — they're key navigational aids for assistants.

## File types worth listing, by ecosystem

Include source and meaningful config; match the project's stack. Examples:

- **Swift / Obj-C:** `.swift`, `.h`, `.m`, `.metal`, `.entitlements`, `.plist`
- **JVM (Java / Scala / Kotlin):** `.java`, `.scala`, `.kt`, `.gradle`, `.sbt`
- **Python:** `.py`, `.toml`, `.cfg`
- **JS / TS:** `.js`, `.ts`, `.jsx`, `.tsx`, and meaningful `.json`
- **General:** `.md`, `.yml`/`.yaml`, `.toml`, `.sh`, and notable config files

## Maintenance mode

Once an index exists, keep it honest. Update `project-index.md` whenever you:

- Create a new file → add its entry under the right directory.
- Move or rename a file → move/rename its entry.
- Delete a file → remove its entry.
- Notice it's stale during a recon → reconcile it against reality and refresh the
  date.
- Learn how the user distinguishes this project from a similar one — for example
  after Claude reports identical descriptions via claude-bridge's `list_roots` and
  the user explains how the projects differ → integrate their answer into this
  project's `> About:` line on the next indexing pass, and refresh its
  `(as of …)` date.

Prefer a targeted edit (add/move/remove the affected lines + bump the date) over
regenerating the whole file. Regenerate fully only when the index has drifted far
from the actual tree.

A good closing instruction to fold into any task that creates, moves, or deletes
files:

> After completing the work, update `project-index.md` to reflect any files you
> created, moved, or deleted, and refresh the "Last updated" date.

## A note on honesty

Every description should reflect what you actually read. If you didn't open a file,
don't invent a purpose for it from its name — list it with a thin description, or
open it. A map that lies is worse than a map with gaps.
