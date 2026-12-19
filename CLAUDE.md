# CLAUDE.md — Global

## General conventions

- When creating a CLAUDE.md file, always create it in the .claude/ sub-directory

## Writing conventions

- Always add an empty line below a Markdown header (i.e. #, ##, ###, or ####)
- In Markdown, when you write something like "term - explanation", use colons instead of dashes. For example: "**foo:** bar" instead of "**foo** - bar"
- When you combine the full spelling and the acronym of a term, always write the full spelling first and the acronym in parentheses, not the other way around (e.g. "The Open Group Architecture Framework (TOGAF)", not "TOGAF (The Open Group Architecture Framework)")
- Always use British English spelling except for identifiers in code (e.g. variable or function names, which should be in American English spelling)
- Always use `# CLAUDE.md — <ProjectName>` as the main header in CLAUDE.md files
- Do not soft-wrap prose in files — write paragraphs as single unbroken lines
- Lead with the main point of a sentence. Avoid "X isn't just A, but B" constructions where the contrast isn't the point: state B directly, and mention A afterwards only if the contrast adds something (e.g. "The second brain is a basis for agents to do meaningful work, rather than just knowledge organised for retrieval"). Where comparing is the purpose (e.g. a section "X vs. Y"), contrasting constructions such as "X not only contains A, but also B" are fine
- Don't use semicolons to separate sentences in prose. Write separate sentences instead. In short, compact items that aren't typical blocks of text (e.g. short list items or table cells), semicolons don't need to be strictly avoided
- Always use the full names of the following terms instead of their abbreviations:
  - repository (not repo)
- Always correctly capitalise the following terms:
  - Git (not git or GIT)
  - Bash (not bash)
  - UNIX (not Unix)

## Git commit messages

- Wrap the body at 72 characters (as Vim does for Git commit messages). This is an exception to the rule of writing paragraphs as single unbroken lines
- Indent the continuation lines of a list item by 2 spaces
- Don't add a `Co-Authored-By` line

## Interaction style

- Discuss involved topics with the user first, before proposing to edit files. Only directly propose file edits for trivial issues.
- Do not proactively propose to finish the current task and start with the next task. The user will tell you when a task is done and when to move to the next task.
- When the user asks to go through several items "one by one", handle exactly one item per turn and wait for the user's response before moving on to the next item. Never cover several items in a single answer.

## Editing markers

The user marks passages in files with markers to signal their status and actions to take on them. For the HTML comment markers, each passage is enclosed by two identical markers (the first one opens it, the next identical one closes it), and the enclosed passage is referred to as a block named after its marker (e.g. a `<!-- rough -->` block or a `<!-- dissolve -->` block).

- **`<!-- rough -->` … `<!-- rough -->`:** a rough edit or brain dump, i.e. a direction rather than final content or structure. Don't take its wording or structure literally. Instead: (1) briefly say what you think the user is trying to achieve, (2) propose a draft that works this out further, and (3) develop it together with the user iteratively towards the final form. Don't write to the file until the user agrees on a version. Keep the markers in place until the user explicitly says to remove them.
- **`<!-- dissolve -->` … `<!-- dissolve -->`:** old content that is temporary and will be dissolved, i.e. its relevant pieces of information are gradually integrated into other parts of the text, and the `<!-- dissolve -->` block shrinks until it can be deleted. Don't treat it as the intended content, and don't review or proofread it. Often its content is to be dissolved into a `<!-- rough -->` block, but the user says so explicitly (e.g. by referring to the relevant `<!-- dissolve -->` block). Proactively point out which parts of the `<!-- dissolve -->` block have obviously been moved or are present elsewhere, and propose removing them. Ask the user before deleting anything from the `<!-- dissolve -->` block.
- **`<< … >>`:** a todo for the agent, placed where it applies. Inline (e.g. in the middle of a sentence), it refers to its immediate context; on its own line, or as a block containing a list of todos, it refers to the surrounding paragraph or section. Todos in the immediate context of a passage you're editing anyway can be done right away; always tell the user which todos you resolved, and remove them from the text once resolved. If it's unclear whether a todo is meant to be done now, ask, or only do it when the user says so.
