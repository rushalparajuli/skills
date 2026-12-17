---
name: issue-report
description: Turn notes about a bug, improvement, or feature into a short, plain-language issue report. Use when the user asks to draft or revise an issue or ticket.
---

# Write an issue report

Write so someone unfamiliar with the project can understand the issue on the first read. Be brief and specific. Use only facts the user provided or that you verified; identify missing details instead of inventing them. Keep code paths, file names, and implementation details out of the report unless the user asks for them.

When an example helps, make it broadly understandable across products and regions. For example, describe a Save action that does not keep changes instead of referring to a particular app or team.

Use the format below. Put `___` on its own line between the title and every section. Do not add a separator after the last section or wrap the report in a code block.

- Title: Start with `bug:`, `improve:`, or `feat:` and describe the issue in a few plain words.
- Summary: State the problem or request in one or two short sentences.
- Steps to Reproduce: Use short bullets for a bug. For an improvement or feature, describe the current workflow if relevant. If the steps are unknown, say so.
- Expected Behavior: Use short bullets describing what should happen. Include `should be` in each point.
- Observed Behavior: Use short bullets describing what actually happens. For a new feature with no current behavior, say `Not applicable`.

## Format

```text
bug/improve/feat: Short, clear title

___

**Summary**
One or two sentences.

___

**Steps to Reproduce**
- First action.
- Next action.

___

**Expected Behavior**
- The result should be clear and correct.

___

**Observed Behavior**
- State what happens now.
```
