# claude-obsidian-commands
Claude Code slash commands for writing work notes into an [Obsidian](https://obsidian.md) vault. Designed around Steph Ango's "Life OS" template conventions (categories as wikilinks, a `References` folder for general notes, Templater-based templates), but should work with any vault that follows similar patterns.

## Commands

| Command | Description |
|---------|-------------|
| `/note-commit <note name> [commit ref] [\| template]` | Summarize a git commit and append it to a note |
| `/note-topic <note name> [\| template]` | Summarize the current Claude conversation and append it to a note |
| `/planner-note <search query>` | Find a Microsoft Planner task, create a linked note, and add it to the current month's todo list |

All three commands create the note if it doesn't exist (using a template you specify), or append to it if it does.

## Install

1. Clone this repo somewhere convenient.
2. Copy the command files into your user commands directory:
   ```bash
   cp commands/*.md ~/.claude/commands/
   ```
3. Copy the example config and fill in your values:
   ```bash
   cp config.example.json ~/.claude/obsidian-commands.config.json
   ```
4. Edit `~/.claude/obsidian-commands.config.json`.

## Configuration

The commands read `~/.claude/obsidian-commands.config.json` at runtime. Fields:

| Field | Description |
|-------|-------------|
| `vaultPath` | Absolute path to your Obsidian vault |
| `notesDir` | Subdirectory where general notes live (default: `References`) |
| `todosDir` | Subdirectory for monthly todo files (default: `Todos`) |
| `templatesDir` | Subdirectory where Templater templates live (default: `Templates`) |
| `defaultTemplate` | Template name used by `/note-commit` and `/note-topic` when none is specified |
| `planner.tenantId` | Azure AD tenant ID (GUID) — only needed for `/planner-note` |
| `planner.plans` | Array of `{ name, id }` Planner plans to search, in order |
| `planner.scriptPath` | Absolute path to a `planner.ps1` helper supporting `list-tasks` and `task-details` subcommands |
| `planner.template` | Template name used when creating a Planner note |

Only fill in the `planner` section if you actually use `/planner-note`.

## Optional: auto-reminder hook

If you want Claude Code to automatically remind you to run `/note-commit` after every `git commit`, add a `PostToolUse` hook to your `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'read -r input; if echo \"$input\" | jq -e \".tool_input.command\" -r 2>/dev/null | grep -q \"git commit\"; then echo \"{\\\"hookSpecificOutput\\\":{\\\"hookEventName\\\":\\\"PostToolUse\\\",\\\"additionalContext\\\":\\\"A git commit was just made. Remind the user to run /note-commit to log this commit to their Obsidian vault.\\\"}}\"; fi'"
          }
        ]
      }
    ]
  }
}
```

The hook inspects every Bash tool invocation, checks whether the command contained `git commit`, and if so injects a reminder back into the conversation so Claude nudges you to log the commit. Requires `jq` on your `PATH`.

## Template conventions

The commands assume Templater-style templates with YAML frontmatter and optional `<% ... %>` expressions. Two common expressions are handled:

- `<% tp.date.now() %>` — replaced with today's date (`YYYY-MM-DD`)
- `<% await tp.file.move(...) %>` — stripped (the commands write the file to the configured `notesDir` directly)

Templates live in `<vaultPath>/<templatesDir>/<name>.md`.

## Writing style

The commands are opinionated about how the notes themselves look:

- **Brief and practical** — a few lines or bullet points, not full documentation.
- **Heavy use of `[[wikilinks]]`** for domain concepts (entities, classes, jobs, enums). First occurrence only; subsequent mentions use plain text.
- **No scaffolding headers** like `## Summary` or `### Details` — just write naturally.
- **Focus on the why**, not the what — the git diff or conversation already captures what changed.
- **No empty first line** — the file starts directly with the `---` frontmatter delimiter.
- **No blank lines immediately after headers**.

If you want to customize the tone or conventions, edit the `## Writing style` section at the bottom of each command file.

## Planner helper script

`/planner-note` shells out to a PowerShell script that wraps the Microsoft Graph Planner API. This repo does **not** include that script — you provide your own and point `planner.scriptPath` at it. The command expects two subcommands:

```
planner.ps1 list-tasks    -PlanId <plan-id>
planner.ps1 task-details  -TaskId <task-id> -PlanId <plan-id>
```

## License

MIT
