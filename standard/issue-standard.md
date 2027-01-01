# Issue standard

How this repository's issues are organised, whatever tool holds them. `issue-tracker.md` says how each operation below is done in that tool.

How the work on an issue is done is not part of this standard: when an issue is ready, what the human decides, how a change is reviewed and when it may merge. The repository's **working agreement** sets that; its agent instructions name it.

## Issues

- An **issue** has a title, a description, comments, labels, one workflow state, and is open or closed.
- A **spec** is an issue labelled `spec`; its description is the spec. It goes through the same workflow states and carries a triage label like any other issue.
- A **sub-issue** is a child issue of another issue, its parent; a spec's sub-issues hold the feature's work. A sub-issue names the issues it is **blocked by**, and has a **rank** among its parent's sub-issues: its place in the sequence they are to be worked in. Blockers come first; rank orders what they leave.
- An issue is named by its ID in the tool, in comments, links and commit messages alike.
- Decisions and progress go into comments on the issue they concern.

## Workflow states

An open issue is in exactly one state. A new one starts in `backlog`.

| State | The issue |
| --- | --- |
| `backlog` | is not ready to be worked, or waits for an answer |
| `ready` | is refined and can be claimed |
| `in-progress` | is claimed and being worked |
| `review` | has a pull request that is being reviewed or waits for acceptance |

An issue moves through them in that order. It goes from `review` back to `in-progress` when its change needs more work, and from any state back to `backlog` when it turns out not to be ready or all of it waits for an answer.

**Claiming** an issue moves it to `in-progress`, before any work on it. A move back to `backlog` ends the claim, and a comment says why.

Where instructions name these states by `status:` labels, `status:backlog` is `backlog`, `status:todo` is `ready`, `status:in_progress` is `in-progress`, `status:in_review` is `review`. Their `needs:god`, a question only the human can answer, is `needs-info`. `needs:acceptance` and the `autonomy:` labels are the same in both.

**Done** is a closed issue, never a workflow state: closed with reason `completed` and the commit that fixed it, once the work is merged and verified.

## Triage labels

An issue carries one triage label at a time:

- In `backlog`: `needs-triage` when it still has to be looked at, `needs-info` when it waits for an answer.
- From `ready` until it closes or goes back to `backlog`: its **autonomy level**, how far an agent works on it alone.
  - `autonomy:1`: the human approves the plan and accepts the change.
  - `autonomy:2`: the human accepts the change.
  - `autonomy:3`: the agent works alone.

  Once a level is set, only the human raises it.

An issue in `review` also carries `needs:acceptance` while the change waits for the human's acceptance, and loses it when it goes back to `in-progress` or `backlog`.

An issue that will not be done is closed with reason `wontfix` and a comment saying why.

A change of workflow state and a change of triage label are one write, which removes the label being replaced. Where the tool can, a write fails if the issue changed since it was read, instead of overwriting that change.

## Frontier

The frontier of a parent issue is its open children in `ready` with no open blocker, first by rank, then oldest.

## Closing a feature

When every sub-issue of a spec is closed:

1. **Harvest.** Read the spec and every sub-issue with its comments, and carry over what still matters into the repository's lasting docs, as its `AGENTS.md` says.
2. **Close** the spec with reason `completed` and a comment naming the harvest commit.

Closed issues stay readable in the tool; nothing is deleted.
