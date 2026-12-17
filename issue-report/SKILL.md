---
name: issue-report
description: Turn notes about a bug, improvement, or feature into a short, plain-language issue report in one copyable block. Use when the user asks to draft or revise an issue or ticket.
---

# Write an issue report

Write so someone unfamiliar with the project can understand the issue on the first read. Be brief and specific. Use only facts the user provided or that you verified; identify missing details instead of inventing them. Keep code paths, file names, and implementation details out of the report unless the user asks for them.

When an example helps, make it broadly understandable across products and regions. For example, describe a Save action that does not keep changes instead of referring to a particular app or team.

For a finished ticket, the entire final response must be exactly **one fenced `text` code block** containing the title and all sections. This gives the user one copy button for the whole ticket. Do not put labels, explanations, or another block before or after it. Inside the block, use plain section headings and put `___` on its own line between the title and each section. Do not add a separator after the last section. Use final, paste-ready content, with no placeholders. If essential details are unknown, state that plainly in the relevant section instead of inventing them.

- Title: Start with `bug:`, `improve:`, or `feat:` and describe the issue in a few plain words.
- Summary: State the problem or request in one or two short sentences.
- Steps to Reproduce: Use short bullets for a bug. For an improvement or feature, describe the current workflow if relevant. If the steps are unknown, say so.
- Expected Behavior: Use short bullets describing what should happen. Include `should be` in each point.
- Observed Behavior: Use short bullets describing what actually happens. For a new feature with no current behavior, say `Not applicable`.

Use these exact plain headings: `Summary`, `Steps to Reproduce`, `Expected Behavior`, and `Observed Behavior`. Follow this generic example's shape, replacing its content with the actual issue:

```text
improve: Make settings easier to find

___

Summary
Settings are difficult to scan in the current panel.

___

Steps to Reproduce
- Open the settings panel.

___

Expected Behavior
- Settings should be grouped by purpose.

___

Observed Behavior
- Settings appear in one crowded list.
```
