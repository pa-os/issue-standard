# Issue tracker: GitHub

Issues live as GitHub issues of this repository and follow the issue standard (`issue-standard.md`). This file says how its operations are done here: with the `gh` CLI, run from the repository root (`gh issue <command> --help`).

## The standard's terms here

- **Workflow state**: a label, `backlog`, `ready`, `in-progress` or `review`; an open issue carries exactly one. One that carries none yet counts as `backlog`; add `backlog` with your first write to it.
- **Spec**: the label `spec`. **Sub-issue**: GitHub's sub-issue; its parent is `parent`. **Blocked by**: GitHub's "blocked by" relationship, `blockedBy`. **Rank**: the sub-issue's place in its parent's list of sub-issues, `subIssues`.
- **ID**: the issue number, written `#12`.
- **Closed**: the close reason is `completed`. GitHub has no reason `wontfix`: an issue closed as `wontfix` has the reason `not planned` and the label `wontfix`. The fixing commit is named in the closing comment, or by the merged pull request that closed the issue.
- GitHub does not fail a write because the issue changed since it was read. Read the issue again directly before you claim it.

## Operations

- **Publish**: first look for an issue that already covers it with `gh issue list --state all --search "<words>"`, then `gh issue create --title "..." --body-file <file> --label backlog --label needs-triage`. A spec also gets `--label spec`, and an issue for a part that waits for an answer gets `needs-info` in place of `needs-triage`. Publish sub-issues blockers first, each with `--parent <spec>` and `--blocked-by <number>`; a new sub-issue goes to the end of its parent's list.
- **Fetch**: `gh issue view <number> --comments` with the number the user gave. Its place in the structure: `gh issue view <number> --json labels,parent,subIssues,blockedBy,state,stateReason`.
- **Comment**: `gh issue comment <number> --body-file <file>`.
- **List**: `gh issue list --state open --limit 1000 --label <label>`, one `--label` per label the issues must all carry; add `--search "sort:created-asc"` for oldest first. Open issues without a triage label: `gh issue list --state open --limit 1000 --search "-label:needs-triage -label:needs-info -label:autonomy:1 -label:autonomy:2 -label:autonomy:3"`.
- **Change state or labels**: one `gh issue edit` call that adds the new labels and removes the ones the issue carries in their place, such as `gh issue edit <number> --add-label ready,autonomy:2 --remove-label backlog,needs-triage`.
- **Claim**: `gh issue view <number> --json labels,assignees`; if it is still in `ready` and has no assignee, `gh issue edit <number> --add-label in-progress --remove-label ready --add-assignee @me`.
- **Back to backlog**, where the standard allows it: `gh issue comment <number> --body-file <file>` with the four things the standard names, then `gh issue edit <number> --add-label backlog,needs-info --remove-label in-progress,autonomy:3 --remove-assignee @me`, with the workflow state, autonomy level and assignee the issue carries in place of those in the example, and `needs:acceptance` removed too if it carries it.
- **Review**: open the pull request with `Closes #<number>` in its description, then `gh issue edit <number> --add-label review --remove-label in-progress`. Merging the pull request closes the issue with reason `completed`.
- **Acceptance**: when the change waits for the human's acceptance, `gh issue edit <number> --add-label needs:acceptance`. When the human returns the change, `gh issue edit <number> --add-label in-progress --remove-label review,needs:acceptance`.
- **Close**: `gh issue close <number> --reason completed --comment "Fixed by <commit>"` for an issue no pull request closed, and, for one that will not be done, `gh issue edit <number> --add-label wontfix` followed by `gh issue close <number> --reason "not planned" --comment "<why>"`. On an issue that is already closed, `--comment` is dropped: use `gh issue comment`.
- **Rank**: move a sub-issue with `gh api -X PATCH repos/{owner}/{repo}/issues/<parent>/sub_issues/priority -F sub_issue_id=<id> -F after_id=<id>` (or `before_id`). These are issue IDs, not numbers: `gh api repos/{owner}/{repo}/issues/<number> --jq .id`.
- **Frontier**: `gh issue view <parent> --json subIssues` lists the sub-issues in rank order. Take the open ones, and for each read `gh issue view <number> --json labels,blockedBy`: it is on the frontier when it carries `ready` and no issue in `blockedBy` is open (`--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'` prints `0`).
- **Closed features**: `gh issue list --state closed --label spec`, then `gh issue view <number> --comments`.

## Pull requests as a triage surface

**PRs as a request surface: no.** Set to `yes` if this repository treats pull requests from outside as feature requests; `/triage` reads this flag.
