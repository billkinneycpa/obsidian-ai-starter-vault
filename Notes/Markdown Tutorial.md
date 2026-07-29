---
created: 2026-07-29
---

# Markdown in 10 Minutes

Everything in this vault is a plain text file. Markdown is just a handful of typing conventions that make plain text render nicely. Try it: toggle between Reading view and Source mode (Ctrl+E) on this note to see both sides of each example.

## 1. Headings

```
# Big heading
## Section
### Subsection
```

More `#` = smaller heading. That's the whole system.

## 2. Emphasis

```
**bold**, *italic*, ==highlight==, ~~strikethrough~~
```

Renders as: **bold**, *italic*, ==highlight==, ~~strikethrough~~

## 3. Lists and checkboxes

```
- Gather K-1s
- Review depreciation schedule
	- Tab indents a sub-item
1. Numbered lists work too

- [ ] Open task
- [x] Done task
```

- Gather K-1s
- Review depreciation schedule
	- Tab indents a sub-item

1. Numbered lists work too

- [ ] Open task
- [x] Done task

Checkboxes are clickable in Reading view. Action items in your meeting notes work exactly this way.

## 4. Links

```
[[Example Project]]                  ← wiki-link to another note in the vault
[[Example Project|that project]]     ← same link, custom display text
[IRS](https://www.irs.gov)           ← regular web link
```

Wiki-links are the magic: type `[[` and Obsidian autocompletes every note in the vault. They power backlinks and the graph view.

## 5. Tables

```
| Client | Entity | Status |
|--------|--------|--------|
| Carlson | 1040 | Extension |
| Rivertown Dental | 1120S | Filed |
```

| Client | Entity | Status |
|--------|--------|--------|
| Carlson | 1040 | Extension |
| Rivertown Dental | 1120S | Filed |

Pipes and dashes. Ugly to type by hand, which is why the AI writes most of them. (Names above are made up.)

## 6. Frontmatter (the important one)

Every note can start with a block fenced by `---` lines:

```
---
created: 2026-07-29
status: active
due: 2026-10-15
---
```

This is YAML frontmatter: structured fields on top of a text file. Obsidian shows it as Properties; an AI reads and writes it as data. This one block is why plain text files can behave like a database. Open [[Example Project]] to see it in use.

## 7. Quotes and callouts

```
> A plain block quote.

> [!warning] Deadline
> Extension returns are due 2026-10-15.
```

> A plain block quote.

> [!warning] Deadline
> Extension returns are due 2026-10-15.

Callouts are an Obsidian extension of markdown: `[!note]`, `[!tip]`, `[!warning]` make colored boxes.

## 8. Code blocks

Three backticks fence off literal text so it renders exactly as typed:

```
Anything in here keeps its formatting.
Good for AI prompts, scripts, and examples like this note.
```

## 9. Why this matters for AI

- Any AI can read and write these files. No export, no API, no integration project.
- Everything is inspectable: what the AI did is a diff in a text file, not a mystery in an app.
- The files outlive every app. Markdown from 2010 still opens today; the notes you make now will open in 2040.

Sections 1-8 are the entire technical barrier to running this system. If you can type `**bold**`, you're qualified.
