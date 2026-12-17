---
name: project-tracker
description: Check the Cloudstack Nexus and Go project boards for tickets assigned to the user by Status, and inspect their pull requests for authors and the user's review involvement. Use for questions about these boards or PR queues, including requests for full details.
---

# Project tracker

Answer read-only questions about these exact sources:

| Project | Board | Pull requests |
| --- | --- | --- |
| Nexus | https://github.com/orgs/cloudstack-llc/projects/12/views/1 | https://github.com/cloudstack-llc/msty-nexus/pulls |
| Go | https://github.com/orgs/cloudstack-llc/projects/8/views/1 | https://github.com/cloudstack-llc/msty-go/pulls |

Do not create, edit, move, comment on, review, or merge any ticket or PR as part of this skill.

## Identity and coverage

- Resolve "me" from the authenticated GitHub account at the time of the request. Prefer the GitHub connection's user-login/profile action when available. If using GitHub CLI, `gh api user --jq .login` must succeed. If identities differ between access methods, confirm which account the user means before deciding assignment or review status.
- Fetch live data for the requested source and state the retrieval time. Never treat a previous answer or a list page's first batch as complete. Follow pagination or raise the fetch limit until all matching items are covered. If access, permissions, view filters, or a result cap prevents complete coverage, say exactly what was checked and what remains unknown.
- Use the linked views as the default scope. Check whether a view has filters that hide project items; if the user asks for the entire project, include all accessible project items and identify that broader scope. Keep Nexus and Go separate unless the user asks for a combined view.

## Assigned tickets and status

- For each requested board, find every visible item assigned to the authenticated user. Use the project's actual `Status` field for categories such as Backlog, Next, and In Progress. Keep the board's exact status names and show items with no Status under `No status`. Do not infer status from issue state, labels, or column position unless the board uses that as its Status field.
- When project-capable GitHub tools are available, use them. With an authenticated GitHub CLI, `gh project item-list 12 --owner cloudstack-llc --query "assignee:<login>" --field Status --format json --limit <sufficient-limit>` covers Nexus; use project `8` for Go. Check the returned item count against `totalCount` and fetch more if needed. If the CLI is unauthenticated or lacks project access, use an authenticated board view when available. Do not silently substitute repository issue search: it cannot establish the board's Status or include all board item types.
- Default answer: group by project, then exact Status; give a count and each ticket's title, issue or PR number and repository when present, and direct link. Include draft items if assigned and visible. For a requested ticket, retrieve its description, assignees, labels, dates, milestones, linked PRs, comments, and available project fields as relevant; distinguish missing values from unavailable data.

## Pull requests and review involvement

- For each requested repository, list all PRs in the requested state; default to open PRs, including drafts. Use the GitHub connection when it can supply the data, otherwise an authenticated GitHub CLI or browser. Paginate the full result set. Report each PR's number, title, link, author, and state.
- Check whether the authenticated user is **currently requested to review directly**, **currently requested through a team they belong to**, **has already submitted a review**, or has **no verified review involvement**. These are distinct. Compare logins rather than display names. Verify team membership before claiming a team request applies to the user. A past review does not by itself mean a review is currently requested; a missing direct request does not rule out a team request. If the available data cannot settle the question, report `Unknown` and why.
- On request for full PR details, retrieve the available description, author, dates, branches, draft/merge state, labels, assignees, requested users and teams, review history and decisions, comments and threads, changed files or diff, commits, and checks. Present all details the user asks for, with direct links, without performing a code review unless separately requested.

Keep ordinary answers concise. Expand to every requested ticket, PR, or detail when the user asks for a complete list or full details; never imply completeness when data was truncated or inaccessible.
