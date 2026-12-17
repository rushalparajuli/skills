---
name: issue-report
description: Turn notes about a bug, improvement, or feature into a short, plain-language issue report with a copy-ready title and description. Use when the user asks to draft or revise an issue or ticket.
---

# Write an issue report

Write so someone unfamiliar with the project can understand the issue on the first read. Be brief and specific. Use only facts the user provided or that you verified; identify missing details instead of inventing them. Keep code paths, file names, and implementation details out of the report unless the user asks for them.

When an example helps, make it broadly understandable across products and regions. For example, describe a Save action that does not keep changes instead of referring to a particular app or team.

Return the finished ticket in two separate fenced blocks labeled **Title** and **Description**, so each can be copied into its own field. Use a `text` block for the title and a `markdown` block for the description. Put only final, paste-ready text inside the blocks: no placeholders, instructions, or commentary. In the Description block, use the headings below in order and put `___` on its own line between sections. Do not add a separator after the last section. If essential details are unknown, state that plainly in the relevant section instead of filling them in.

- Title: Start with `bug:`, `improve:`, or `feat:` and describe the issue in a few plain words.
- Summary: State the problem or request in one or two short sentences.
- Steps to Reproduce: Use short bullets for a bug. For an improvement or feature, describe the current workflow if relevant. If the steps are unknown, say so.
- Expected Behavior: Use short bullets describing what should happen. Include `should be` in each point.
- Observed Behavior: Use short bullets describing what actually happens. For a new feature with no current behavior, say `Not applicable`.

Use these exact Description headings: `**Summary**`, `**Steps to Reproduce**`, `**Expected Behavior**`, and `**Observed Behavior**`.
