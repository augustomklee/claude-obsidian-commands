---
name: 'note-commit'
description: 'Summarize a git commit and add notes to an Obsidian vault note'
---
# Note Commit
Summarize a git commit and append the summary to an Obsidian note in the user's vault.

## Configuration

Before doing anything else, read `~/.claude/obsidian-commands.config.json` to load configuration. Required fields:

- `vaultPath` — absolute path to the Obsidian vault
- `notesDir` — subdirectory for notes (e.g. `References`)
- `templatesDir` — subdirectory for templates (e.g. `Templates`)
- `defaultTemplate` — template name used when none is provided

If the config file does not exist, tell the user to copy `config.example.json` to `~/.claude/obsidian-commands.config.json` and fill in their values, then stop.

## Steps

1. **Parse arguments**: `$ARGUMENTS` should contain the note name and optionally a template name. If a commit ref is also provided (e.g. `HEAD~2` or a SHA), use that; otherwise default to `HEAD`. Examples:
   - `MyFeature` — note name only, uses `defaultTemplate`
   - `MyFeature 7a9b1cd6` — note name + commit ref
   - `MyFeature | Software Engineering Template` — note name + template
   - `MyFeature 7a9b1cd6 | Software Engineering Template` — all three
   The template name refers to a file in `<vaultPath>/<templatesDir>/`.
2. **Read the commit**: Run `git log -1 --stat --format="%H%n%s%n%n%b" <ref>` and `git diff <ref>~1..<ref>` to understand the full change.
3. **Read the Obsidian note**: The note will be at `<vaultPath>/<notesDir>/<note name>.md`. Read it to understand existing content and frontmatter. If the note doesn't exist:
   - Read the specified template from `<vaultPath>/<templatesDir>/<template name>.md`
   - Use the template's frontmatter (categories, tags, etc.) as the basis for the new note, replacing Templater expressions: `<% tp.date.now() %>` becomes today's date (YYYY-MM-DD)
   - Ignore any Templater `tp.file.move` lines — the note should be placed at `<vaultPath>/<notesDir>/<note name>.md`
4. **Write the summary**: Append after the frontmatter. If the note already has content, append below it rather than replacing.

## Writing style

These are brief, practical work notes — not formal documentation. Write like you're jotting down what you learned or decided for your future self.

**Focus on learning points and implementation decisions, not code changes.** The diff already captures what changed — the note should capture *why* something was done a certain way, what tradeoffs were considered, or what you discovered along the way. If the commit is purely mechanical (renaming, formatting), keep it to one line.

### Wikilinks

Use `[[wikilinks]]` liberally for domain concepts. These include:
- **Entity/model names**: `[[User]]`, `[[Order]]`, `[[Invoice]]`, `[[Customer]]`
- **Class/file names**: `[[UserService]]`, `[[OrderController]]`, `[[ImportOrdersJob]]`
- **Job and command names**: `[[SyncOrdersJob]]`, `[[ImportCustomersCommand]]`
- **Enums and types**: `[[OrderStatus]]`, `[[PaymentMethod]]`

It's fine to wikilink things that don't have notes yet — Obsidian will create them when clicked. Only wikilink the **first occurrence** of each term; subsequent mentions use plain text.

### Tone and format

- Be concise. A few lines or bullet points is plenty.
- Mention the key files/classes that were changed or created using wikilinks.
- Include short code snippets in fenced blocks if they capture the essence of the change.
- No need for headers like "## Summary" or "### Files changed" — just write naturally.
- Don't list every file changed — focus on the meaningful ones.

### File formatting rules (strict)

- **The first line of the file must never be empty.** The file must start directly with the frontmatter `---` on line 1. When reading a template, the Templater `tp.file.move` line (and any other `<% ... %>` command lines) should be removed, and the `---` should move up — do not leave a blank line where the removed command used to be.
- **Never leave a blank line immediately after a header.** The line right after `#`, `##`, `###`, etc. should contain content, not be empty.
- Always end the file with exactly one trailing newline.

### Examples of good note content

```
Added a filter in [[OrderController]] for each decimal property in [[Order]].
```

```
[[ImportInvoicesJob]]
Runs all [[InvoiceSourceType]]
```

```
Refactored [[PaymentCalculatorService]]
Created new message consumer called [[PaymentBySettlementDateFindRequest]]
```

$ARGUMENTS
