# Issue tracker: git-native-issuez

Issues live in this repository's git refs (`refs/issues/*`) and follow the issue standard (`issue-standard.md`). This file says how its operations are done here: through the `git-issue` MCP tools. When the tools are missing, use the `git issue` CLI (`git issue <command> --help`) and tell the user the server is missing.

## The standard's terms here

- **Workflow state**: `workflow`; the states are set in `.gitissuez`. An issue without one is in the first, `backlog`.
- **Sub-issue**: an issue whose `parent` is set. **Blocked by**: `blocked_by`. **Rank**: `rank`, one sequence over all issues; a parent's sub-issues are sorted by their place in it.
- **ID**: the short ID, a unique prefix of the issue's UUID.
- **Closed**: state `closed`; the close reason is `reason`, the fixing commit `fixed_by`.

## Operations

- **Publish**: first look for an issue that already covers it with `search_issues`, then `create_issue`. Publish sub-issues blockers first, so each `blocked_by` names real IDs, with `parent` set to the spec.
- **Fetch**: `show_issue` with the ID the user gave. A sub-issue's spec is its `parent`.
- **Comment**: `comment_issue`.
- **Change state or labels**: one `edit_issue` call with `workflow`, `add_labels` and `remove_labels` together, and `expect_version` set to the `version` you read.
- **Close**: `set_issue_state` with state `closed`, `reason` (`completed` or `wontfix`), `fixed_by` for a completed issue, and the comment as `comment`.
- **Frontier**: `list_issues` gives each issue's `parent`, `labels`, `blocked` (an open blocker remains) and `effective_workflow`; filter those as the standard says.
- **Closed features**: `git issue ls --state closed --label spec`, then `show_issue`.
- **Share**: `git issue sync origin` shares the issues like a push; run it only when the user asks.
