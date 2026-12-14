# Logbook: Add Socratic Tutor from Jane Street

## Context

MStack had no skill for learning a topic on its own, apart from a plan. Jane Street's [Socratic Tutor](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md) fills that gap. It runs a long teaching session: a diagnostic, a skill map with levels 0-5, one question at a time, strict level rules, spaced review, and a final assessment.

## Decision

Add [Socratic Tutor](../../../skills/socratic-tutor/SKILL.md) as an explicit-only skill, with its text unchanged from upstream. Its own description already limits it to explicit asks ("teach me", "quiz me"), so the Codex metadata disables implicit invocation, as for Bro, Grill Me and Sharpen. It differs from [Grill Me](2026-09-13-add-grill-me.md): Grill Me teaches the concepts around a plan before building it, while Socratic Tutor drills one topic to mastery with no task attached. Jane Street's MIT license is kept in `LICENSES/` and credited in `THIRD_PARTY.md`.

## Rejected

- **Fold it into Grill Me.** Rejected because Grill Me's goal is a shared understanding of a plan; a skill map, strict levels and a final assessment would bury that.
- **Adapt the text.** Rejected for now: upstream does not take changes, so keeping it verbatim makes later upstream updates a plain copy.

## Verification and gaps

Repository validation passed. No live tutoring run has been performed.
