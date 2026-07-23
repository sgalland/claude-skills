---
name: wrap-session
description: End-of-session wrap — save new memories, append a session entry to memory/session-log.md, then prompt the user to run /clear. Use when the user wants to close out a session before clearing context.
---

# wrap-session

Run this at the end of a working session to persist what's worth carrying forward, then hand off to the user to run `/clear`.

You CANNOT invoke `/clear` yourself — it is a built-in CLI command, not a tool. Your final output must clearly instruct the user to run it.

## Steps

Run these in order. Use TodoWrite to track them so the user can see progress.

### 1. Write new memories

Per the memory rules in your system prompt, scan this session for memory-worthy material and save each as its own file in the project's memory directory (path is given in the system prompt under "auto memory"). For each memory:

- Pick the right type (`user`, `feedback`, `project`, or `reference`).
- Use the required frontmatter (`name`, `description`, `metadata.type`).
- For `feedback` and `project` types, structure the body with **Why:** and **How to apply:** lines.
- Add a one-line pointer entry to `MEMORY.md`.
- Update existing memories rather than duplicating; remove any that this session proved stale.

Skip anything excluded by the "What NOT to save" rules (code patterns, git history, ephemeral task state, etc.).

If nothing memory-worthy came up, say so explicitly in the summary — don't invent entries.

### 2. Append a session log entry

Append (do **not** overwrite) to `<memory-dir>/session-log.md`, where `<memory-dir>` is the project's memory directory from the system prompt. If the file doesn't exist yet, create it with a top-level `# Session Log` heading, then add the entry.

Each entry uses this template:

```markdown
## Session — <YYYY-MM-DD> <short title>

**Summary**
<2–6 bullet points: what we worked on, decisions made, anything notable.>

**Files touched**
- `path/to/file` — <one-line what changed / why>
<list every file edited or created this session; omit section if none>

**Notable commands**
- `<command>` — <what it did / outcome>
<only commands that mattered: builds, lints, deploys, generators. Skip routine reads/greps. Omit section if none.>

**Open threads / TODOs**
- <unfinished work, follow-ups, blockers, things the next session should pick up>
<omit section if none>

**Memories written this session**
- `<memory-name>` (<type>) — <one-line gist>
<list each memory file you created/updated in step 1. Omit section if none.>
```

Date: use the date provided in the `# currentDate` block of the conversation context. If none is present, write `<unknown date>` rather than guessing.

Keep the entry tight — this is a log, not a transcript. Aim for something a future session can skim in 30 seconds.

### 3. Hand off to the user

Print a short, clearly-formatted message:

```
Session wrapped.
- Memories written: <N> (or "none")
- Log entry appended to: <full path to session-log.md>

Run /clear to reset context.
```

Do not call any further tools after this message. Do not attempt to invoke `/clear` — there is no tool for it. The user runs it.

## Notes

- This skill writes only to the project's memory directory. It does not modify project source files.
- If the memory directory path isn't visible in the system prompt, stop and ask the user for it rather than guessing.
- If the user has explicitly told you (this session or via a memory) to skip session logging or memory writes, honor that — do the remaining steps and note the skip in the hand-off message.
