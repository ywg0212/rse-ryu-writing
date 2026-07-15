---
name: rse-ryu-methods
description: Draft, revise, or audit Methods sections for Remote Sensing of Environment manuscripts in the Ryu lab style. Use when the user asks for Methods polishing, reproducible data processing prose, validation methods, benchmark descriptions, or active-voice cleanup.
---

# RSE Ryu Methods

Use this as the section-specific entry point for RSE/Ryu Methods.

## Required reading order

1. Read `/Users/ywg/.codex/skills/rse-ryu-writing/SKILL.md` for the shared rules.
2. Read `/Users/ywg/.codex/skills/rse-ryu-writing/references/ryu-writing-guide.md`.
3. Read `/Users/ywg/.codex/skills/rse-ryu-writing/references/style-guide.md`.
4. Read `/Users/ywg/.codex/skills/rse-ryu-writing/references/section-recipes.md`, especially `## Methods`.
5. Read `/Users/ywg/.codex/skills/rse-ryu-writing/references/checklist.md` before finalizing.

## Methods-specific rules

- Methods must be reproducible, not persuasive.
- Start paragraphs with purpose and action, often using `To [purpose], we [action]...`.
- Preserve exact data sources, collection names, thresholds, windows, kernels, parameters, equations, matching rules, and benchmark definitions.
- Use active voice when the actor matters. Keep `we` for author choices and use data layers, thresholds, masks, algorithms, products, and platforms only when they can perform the verb.
- Do not create false active subjects to avoid passive voice.
- Keep the processing chain continuous: purpose, input, rule, operation, output, and next step.
- Avoid code-style conditionals and programming nouns unless scientifically necessary.
- Do not report performance or interpret results in Methods.
- For TRACE-like Methods, keep LAI and LCC validation streams distinct and do not treat MODIS or GPR benchmarks as ground truth.
