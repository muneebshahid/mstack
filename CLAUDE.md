# Repository instructions

- Use [Apply Principles](skills/apply-principles/SKILL.md) for engineering guidance.
- Record decisions, incidents and investigations that future agents would need in [Logbook](skills/logbook/SKILL.md). Only the parent agent writes to `.agents/logbook/`.
- Keep links between skills relative to the file containing them.
- Do not commit credentials, private keys, access tokens, personal data, private repository material, machine-specific absolute paths or generated caches.
- Before release, run `python3 scripts/validate.py`. In Codex, also run the bundled `skill-creator` validator on changed skills.
