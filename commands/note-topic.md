---
name: 'note-topic'
description: 'Summarize a topic discussed in the Claude session and add notes to an Obsidian vault note'
---
# Note Topic
Summarize a topic from the current conversation and append the summary to an Obsidian note in the user's vault.

## Configuration

Before doing anything else, read `~/.claude/obsidian-commands.config.json` to load configuration. Required fields:

- `vaultPath` — absolute path to the Obsidian vault
- `notesDir` — subdirectory for notes (e.g. `References`)
- `templatesDir` — subdirectory for templates (e.g. `Templates`)
- `defaultTemplate` — template name used when none is provided

If the config file does not exist, tell the user to copy `config.example.json` to `~/.claude/obsidian-commands.config.json` and fill in their values, then stop.

## Steps

1. **Parse arguments**: `$ARGUMENTS` should contain the note name and optionally a template name. Examples:
   - `Cashflow Calculation` — note name only, uses `defaultTemplate`
   - `Cashflow Calculation | Software Engineering Template` — note name + template
   The template name refers to a file in `<vaultPath>/<templatesDir>/`.
2. **Identify the topic**: Review the current conversation to identify the relevant discussion points, decisions, findings, or conclusions related to the note name.
3. **Read the Obsidian note**: The note will be at `<vaultPath>/<notesDir>/<note name>.md`. Read it to understand existing content and frontmatter. If the note doesn't exist:
   - Read the specified template from `<vaultPath>/<templatesDir>/<template name>.md`
   - Use the template's frontmatter (categories, tags, etc.) as the basis for the new note, replacing Templater expressions: `<% tp.date.now() %>` becomes today's date (YYYY-MM-DD)
   - Ignore any Templater `tp.file.move` lines — the note should be placed at `<vaultPath>/<notesDir>/<note name>.md`
4. **Write the summary**: Append after the frontmatter. If the note already has content, append below it rather than replacing.

## Writing style

These are brief, practical work notes — not formal documentation. Write like you're jotting down what you learned or discussed for your future self.

### Wikilinks

Use `[[wikilinks]]` liberally for domain concepts. These include:
- **Entity/model names**: `[[User]]`, `[[Order]]`, `[[Invoice]]`, `[[Customer]]`
- **Class/file names**: `[[UserService]]`, `[[OrderController]]`, `[[ImportOrdersJob]]`
- **Job and command names**: `[[SyncOrdersJob]]`, `[[ImportCustomersCommand]]`
- **Enums and types**: `[[OrderStatus]]`, `[[PaymentMethod]]`

It's fine to wikilink things that don't have notes yet — Obsidian will create them when clicked. Only wikilink the **first occurrence** of each term; subsequent mentions use plain text.

### Tone and format

- Be concise. A few lines or bullet points is plenty.
- Mention the key files/classes that are relevant using wikilinks.
- Include short code snippets in fenced blocks if they capture the essence of what was discussed.
- No need for headers like "## Summary" or "### Details" — just write naturally.
- Focus on decisions, findings, or conclusions — not the back-and-forth of the conversation.

### File formatting rules (strict)

- **The first line of the file must never be empty.** The file must start directly with the frontmatter `---` on line 1. When reading a template, the Templater `tp.file.move` line (and any other `<% ... %>` command lines) should be removed, and the `---` should move up — do not leave a blank line where the removed command used to be.
- **Never leave a blank line immediately after a header.** The line right after `#`, `##`, `###`, etc. should contain content, not be empty.
- Always end the file with exactly one trailing newline.

### Examples of good note content

```
Discussed how [[PaymentCalculatorService]] handles holiday adjustments. It uses [[BusinessDayConvention]] to shift settlement dates forward when they fall on a holiday.
```

```
[[ImportOrdersJob]] fails silently when the API returns a 204. Added error handling to raise on empty responses.
```

```
The [[Order]] decimal filters work by building a dynamic LINQ expression per property. Each decimal column in [[OrderController]] gets its own filter parameter.
```

$ARGUMENTS
