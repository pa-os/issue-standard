# Issue standard

How this repository's issues are organised and worked, whatever tool holds them. `issue-tracker.md` says how each operation below is done in that tool.

## Issues

- An **issue** has a title, a description, comments, labels, one workflow state, and is open or closed.
- A **spec** is an issue labelled `spec`; its description is the spec. It goes through the same workflow states and carries a triage label like any other issue.
- A **sub-issue** is a child issue of another issue, its parent; a spec's sub-issues hold the feature's work. A sub-issue names the issues it is **blocked by**, and has a **rank** among its parent's sub-issues: its place in the sequence they are to be worked in. Blockers come first; rank orders what they leave.
- An issue is named by its ID in the tool, in comments, links and commit messages alike.
- Decisions and progress go into comments on the issue they concern.

## Workflow states

`backlog`, `ready`, `in-progress`, `review`, in that order. A new issue starts in `backlog`.

New evidence, most often found while an issue is `in-progress`, may show that it is not ready after all. The agent first tries to answer the question the evidence raises itself. When it cannot:

- On an `autonomy:1` issue, where the human is not asked, it comments what it found and moves the issue **back to `backlog`** with `needs-triage`, or with `needs-info` when a question to someone is open. That write ends the claim.
- On any other issue it puts the question to the human in a comment, and the issue stays `in-progress` while they clear it up. Only the human moves such an issue back to `backlog`.

**Done** is a closed issue, never a workflow state: closed with reason `completed` and the commit that fixed it, once the work is merged and verified.

## Triage labels

An issue carries one triage label at a time:

- `needs-triage` or `needs-info` while in `backlog`.
- Its **autonomy level** (`autonomy:1`, `autonomy:2` or `autonomy:3`) from the moment it leaves `backlog` until it closes or goes back to `backlog`. An issue leaves `backlog` for `ready`.

An issue that will not be done is closed with reason `wontfix` and a comment saying why.

A change of workflow state and a change of triage label are one write, which removes the label being replaced. Where the tool can, a write fails if the issue changed since it was read, instead of overwriting that change.

## Autonomy levels

The level says how far an agent works on its own. The agent working an issue follows its level from claim to close:

- **`autonomy:1`, agent alone.** The agent claims it, implements and verifies, opens a pull request, moves the issue to `review`, reviews its own change, merges the pull request and closes the issue. The human is not asked.
- **`autonomy:2`, human signs off.** The agent claims it, implements and verifies, opens a pull request and moves the issue to `review`. The human signs off by approving and merging; the issue closes after the merge.
- **`autonomy:3`, human on each step.** Worked only in a session with the human. The agent proposes each step (plan, change, commit, pull request) and acts on it once the human agrees; the human reviews and merges.

The human sets the level and may change it at any time; an issue whose level the human did not name gets `autonomy:2`. An agent may raise it (`1` to `2`, `2` to `3`) when the work turns out to need a judgment call, with a comment saying why; lowering it is the human's decision.

**Claiming** an issue moves it to `in-progress`, before any work on it.

## Frontier

The frontier of a parent issue is its open children in `ready` with no open blocker, first by rank, then oldest. An agent working without the human takes only `autonomy:1` and `autonomy:2` issues from it; `autonomy:3` issues wait until the human starts one.

## Closing a feature

When every sub-issue of a spec is closed:

1. **Harvest.** Read the spec and every sub-issue with its comments, and carry over what still matters into the repository's lasting docs, as its `AGENTS.md` says.
2. **Close** the spec with reason `completed` and a comment naming the harvest commit.

Closed issues stay readable in the tool; nothing is deleted.
