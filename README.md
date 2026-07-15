# RSE Ryu Writing Skill

This repository contains a Codex skill for writing, revising, polishing, and auditing Remote Sensing of Environment manuscripts in a Ryu lab style.

## Contents

- `SKILL.md`: main skill instructions.
- `references/`: detailed writing guide, section recipes, RSE/Ryu phrasing patterns, style guide, and checklist.
- `agents/openai.yaml`: skill agent configuration.
- `section-skills/`: section-specific skill entry points for titles, abstracts, introductions, methods, results, discussions, and conclusions.

## Use

Install or copy this folder into a Codex skills directory, then invoke the `rse-ryu-writing` skill for RSE-style manuscript writing tasks.

For section-level work, copy the folders in `section-skills/` into the same Codex skills directory and invoke the matching skill, such as `rse-ryu-abstract`, `rse-ryu-discussion`, or `rse-ryu-conclusion`.
