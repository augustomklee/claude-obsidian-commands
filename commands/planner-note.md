---
name: "planner-note"
description: "Find a Planner task, create an Obsidian note for it, and add it to the monthly todo list"
---
# Planner Note
Find a Microsoft Planner task, create an Obsidian reference note from it, and add a checkbox to the current month's todo list.

## Configuration

Before doing anything else, read `~/.claude/obsidian-commands.config.json` to load configuration. Required fields:

- `vaultPath` — absolute path to the Obsidian vault
- `notesDir` — subdirectory for notes (e.g. `References`)
- `todosDir` — subdirectory for monthly todo files (e.g. `Todos`)
- `planner.tenantId` — Azure AD tenant ID (GUID)
- `planner.plans` — array of `{ "name": "...", "id": "..." }` objects; search them in order
- `planner.scriptPath` — absolute path to a `planner.ps1` helper that supports `list-tasks` and `task-details` subcommands
- `planner.template` — template name to use for planner notes (file in `<vaultPath>/<templatesDir>/`)

If the config file does not exist, tell the user to copy `config.example.json` to `~/.claude/obsidian-commands.config.json` and fill in their values, then stop.

## Inputs

`$ARGUMENTS` is a search query to find the Planner task (e.g. "Q1 Launch", "compliance review").

## Steps

### 1. Find the task

Search each plan from `planner.plans` in order using the configured planner script:

```
pwsh -NoProfile -Command "& '<planner.scriptPath>' list-tasks -PlanId '<plan.id>'"
```

Grep each plan's output for the search query. If multiple matches are found, show them and ask which one.

Once found, get full details:

```
pwsh -NoProfile -Command "& '<planner.scriptPath>' task-details -TaskId '<task.id>' -PlanId '<plan.id>'"
```

Show the task details to the user before proceeding.

### 2. Determine the note name

Derive a good note name from the task title. Clean it up:

- Remove prefixes like "RE:", "FW:", email artifacts
- Remove dates if they're just scheduling dates (keep if part of the feature name)
- Keep it concise but descriptive

Show the proposed note name to the user. If they don't object, proceed.

### 3. Create the Obsidian note

Read the template at `<vaultPath>/<templatesDir>/<planner.template>.md` and use its frontmatter as the basis for the new note:

- Replace Templater expressions: `<% tp.date.now() %>` becomes today's date (YYYY-MM-DD)
- Ignore any Templater `tp.file.move` lines — the note should be placed at `<vaultPath>/<notesDir>/<note name>.md`

Write a brief summary of the task as the note body. Follow these writing conventions:

- **Be concise.** A few lines or bullet points. These are work notes, not documentation.
- **Use `[[wikilinks]]`** for domain concepts: entity names, classes, jobs, enums. Only wikilink the first occurrence.
- Focus on what needs to be done and why, extracted from the task description.
- Mention who requested it if relevant.
- Add the Teams deep link to the task as the `url` in frontmatter, using this format:
  `https://teams.microsoft.com/l/entity/com.microsoft.teamspace.tab.planner/mytasks?tenantId=<planner.tenantId>&webUrl=https%3A%2F%2Ftasks.teams.microsoft.com%2Fteamsui%2FpersonalApp%2Falltasklists&context=%7B%22subEntityId%22%3A%22%2Fv1%2Fplan%2F<PlanId>%2Fview%2Fboard%2Ftask%2F<TaskId>%22%7D`
  Substitute `<planner.tenantId>`, `<PlanId>`, and `<TaskId>` with the actual values.

### 4. Add to monthly todo list

Append a checkbox line to the current month's todo note at:

```
<vaultPath>/<todosDir>/YYYY-MM.md
```

Use today's date to determine the file name (e.g. `2026-03.md`).

Append: `- [ ] [[Note Name]]`

If the monthly note doesn't exist, create it with minimal frontmatter:

```yaml
---
categories:
  - "[[Todos]]"
created: <today's date YYYY-MM-DD>
---
```

### 5. Confirm

Show the user what was created:

- Note path and content summary
- Monthly todo entry added

## File formatting rules (strict)

These apply to both the created note and the monthly todo file:

- **The first line of the file must never be empty.** The file must start directly with the frontmatter `---` on line 1. When reading a template, the Templater `tp.file.move` line (and any other `<% ... %>` command lines) should be removed, and the `---` should move up — do not leave a blank line where the removed command used to be.
- **Never leave a blank line immediately after a header.** The line right after `#`, `##`, `###`, etc. should contain content, not be empty.
- Always end the file with exactly one trailing newline.

$ARGUMENTS
