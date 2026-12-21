---
name: logbook
description: "Preserve decisions, incidents and investigation findings that future agents would otherwise lose or repeat."
---

# Logbook

Use Logbook where the project has adopted it or the user requests it. Most changes need only a commit message. Workers return evidence. The parent decides what to record and writes the entry.

## Choose a record

- A **decision** explains a choice future agents might undo or revisit, including one reached through investigation.
- An **incident** preserves the cause or fix of a failure the diff alone cannot explain.
- An **investigation** saves findings that someone would otherwise have to reproduce.

Use the [template](references/record-format.md) for the class. Save it at `.agents/logbook/<class>/YYYY-MM-DD-short-description.md` under `decisions`, `incidents` or `investigations`.

## Keep the reasoning

Record the outcome and evidence. Leave out people's names, who suggested what and session history. When preference alone settles a decision, mark it "owner's call" so agents ask before reversing it. Most entries fit in 250 words.

Link related entries, issues, reviews and tests. Use relative links for repository files. Keep the entry with the change it explains. Find its commit with `git log -- <entry>`.

Preserve earlier entries. If a decision changes, add one line below its title linking to the new entry. Use "Superseded by" or "Partly superseded by" with what changed.

Check the Logbook directory with [scripts/validate_logbook.py](scripts/validate_logbook.py).
