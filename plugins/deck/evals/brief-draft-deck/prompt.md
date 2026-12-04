---
description: "Subagent brief: draft deck"
tags: [trigger, brief]
max_turns: 8
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
---

Task: draft a 8-slide markdown deck for the Q4 infrastructure review from the notes in docs/q4-notes.md, presentable in the terminal.
Where: write to slides/q4-review.md only.
Constraints: include a title slide, one comparison slide, and a closing slide. No images.
Return: the file path and the slide titles.
