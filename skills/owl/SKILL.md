---
name: owl
description: Create a new Owl note, or add content to an existing Owl note. Use when the user invokes /owl or asks to create an Owl note or add something to an Owl note, from any working directory.
argument-hint: "<instructions>"
---

# Owl

The user's instruction: $ARGUMENTS

The instruction describes what to put into a note (usually based on the current conversation), and whether it goes into a new note or is added to an existing one.

## 1. New or existing note

**New note:** used unless the instruction refers to an existing note.

**Existing note:** if the instruction describes an existing note (e.g. "add this to the note about X"), find it:

- Read the Owl directory from `~/.config/owl/config.ini` (line `dir=…`). The notes are the `*.md` files directly in it.
- Search the notes by title (the first line of each file) and by content.
- For each candidate, get its title and its date (the expanded timestamp of the filename): `date -r <timestamp> '+%Y-%m-%d %H:%M'`.
- If exactly one note clearly matches, use it.
- Otherwise, show the best matches (at most 10) as a numbered list, each with its date and title, and ask the user which one.

## 2. Content

New note:

```
Title in sentence case

> Added by the /owl skill

Content…
```

- The first line is the title: plain text (no `#`), in sentence case (not title case)
- Then an empty line, the attribution line `> Added by the /owl skill`, an empty line, and the content

Existing note: the content is added at the very end of the note, after a separator, and nothing else in the note is changed:

```
…existing content

* * *

> Added by the /owl skill

Content…
```

For both:

- Refer to other notes only by description (e.g. "the note about the boiler error"), never by filename, link, or title, as these break or change
- Every relative date (e.g. "today", "yesterday", "tomorrow", "last week") is followed by the absolute date in parentheses in the form YYYY-MM-DD, e.g. "today (2026-12-19)"

## 3. Preview

Show the exact content (and for an existing note, which note it's added to, with its date and title) and wait for the user's approval. Revise it as requested. Don't write anything before the user approves.

## 4. Write

New note: pipe the content into `owl --touch` (it creates the file with the correct name in the Owl directory and prints the filename), e.g.:

```bash
owl --touch <<'EOF'
Title in sentence case

> Added by the /owl skill

Content…
EOF
```

Existing note: append the separator, attribution, and content to the end of the file (e.g. with the Edit tool after reading the file), with exactly one empty line between the previous last line and `* * *`.

Then report the filename and title. Don't commit anything.
