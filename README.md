# index-project-skill

A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
that teaches Claude to build and maintain a **`project-index.md`** — a master map
of a codebase that any AI assistant can read in one call to orient itself, instead
of crawling the filesystem. Claude Bridge serves a project's files over MCP and reads
`project-index.md` via its `get_project_index` tool; this skill is what produces
and maintains that file.

## Please fork this!

This is designed to pair with the [Claude Bridge](https://github.com/ranvel/claude-bridge-macos)
macOS app. But it is only a generic template. Feel free to fork this and modify it to suit your specific needs.  

## What's in here

```
index-project-skill/
└── SKILL.md   ← the skill itself (instructions Claude loads)
```

## Install

Claude Bridge installs this for you. In the app's settings, set the skill repo URL
to this repository; the installer clones it into your skills directory (default
`~/.claude/skills/index-project/`) and updates it with `git pull` on subsequent
installs. The skill is considered installed once `SKILL.md` is present in that
folder.

To install manually:

```sh
git clone https://github.com/ranvel/index-project-skill ~/.claude/skills/index-project
```

## What it does

Given a project, the skill walks the tree (skipping build output, dependencies, and
VCS metadata), reads the top of each source file for a one-line description, groups
everything by directory, and writes a dated `project-index.md` at the project root.
After that it keeps the index current as files are created, moved, or deleted.

## A note on writing the index

The index must live at the **project root** so `get_project_index` can find it.
When Claude is working through the Claude Bridge MCP tools alone, those tools are
read-only for project files (writes are scoped to `docs/`), so Claude will generate
the full index content and ask you to save it at the root. In contexts with direct
filesystem write access (e.g. Claude Code), Claude writes it directly. The skill
handles both paths.

## License

MIT — see `LICENSE`.
