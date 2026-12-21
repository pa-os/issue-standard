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

An issue is ready when its description says what is wanted and why, the criteria it is checked against, what is out of scope, which decisions are made, and its change risk with the reason, and the human says it is ready. For `autonomy:1` the description also holds the plan, with a way to undo the change; the human's "ready" approves it.

A review finding that blocks the merge, or a change the human returns, sends the issue from `review` back to `in-progress`.

New evidence, most often found while an issue is `in-progress`, may show that it is not ready after all, or that it needs something only the human can give. The agent first tries to answer the question the evidence raises itself. When it cannot:

- On an `autonomy:3` issue, where the human is not asked, it comments what it found and moves the issue **back to `backlog`** with `needs-triage`, or with `needs-info` when a question to someone is open. That write ends the claim.
- On any other issue it puts the question to the human in a comment, and the issue stays `in-progress` while they clear it up. Only the human moves such an issue back to `backlog`, except when its change risk rises to high (see Autonomy levels).

The part that waits for the answer may move to an issue of its own in `backlog` with `needs-info`, while the rest goes on.

Instructions that name these states by `status:` labels mean the same ones: `status:backlog` is `backlog`, `status:todo` is `ready`, `status:in_progress` is `in-progress`, `status:in_review` is `review`. Their `needs:god`, a question only the human can answer, is `needs-info`.

**Done** is a closed issue, never a workflow state: closed with reason `completed` and the commit that fixed it, once the work is merged and verified.

## Triage labels

An issue carries one triage label at a time:

- `needs-triage` or `needs-info` while in `backlog`.
- Its **autonomy level** (`autonomy:1`, `autonomy:2` or `autonomy:3`) from the moment it leaves `backlog` until it closes or goes back to `backlog`. An issue leaves `backlog` for `ready`.

`needs:acceptance` is not a triage label. An issue in `review` carries it next to its autonomy level while the change waits for the human's acceptance, and loses it when the issue goes back to `in-progress` or `backlog`.

An issue that will not be done is closed with reason `wontfix` and a comment saying why.

A change of workflow state and a change of triage label are one write, which removes the label being replaced. Where the tool can, a write fails if the issue changed since it was read, instead of overwriting that change.

## Autonomy levels

The level says how far an agent works on its own, from 1 (least) to 3 (most). The agent working an issue follows its level from claim to close. At every level it claims the issue, implements and verifies, opens a pull request, moves the issue to `review`, and has the change reviewed by agents that did not build it, each in a fresh context. The levels differ in what the human does:

- **`autonomy:1`, human approves the plan and the change.** As `autonomy:2`, on a plan the human approved before the issue became `ready`.
- **`autonomy:2`, human accepts the change.** Once the review is passed, the agent adds `needs:acceptance`. The human accepts by merging the pull request or by telling an agent in words to merge it; the issue closes after the merge.
- **`autonomy:3`, agent alone.** Once the review is passed, the agent merges the pull request and closes the issue. The human is not asked, unless the review leaves a serious finding unproven (see below).

A review is passed when the repository's checks are green, rerun by the review, every criterion in the issue is met with proof, the change stays inside what the issue asks, and no blocking finding is open. A finding blocks when it is proven and of high or medium severity. One of that severity that is plausible but not proven sends the change to the human's acceptance at any level.

The **change risk** sets the highest level an issue may have. The highest matching row counts, and a doubt between two rows goes to the higher one:

| Change risk | The change touches | Highest level |
| --- | --- | --- |
| high | authentication or authorization; a database's schema or data; money; a new path for data to leave the system; a step that cannot be undone | `autonomy:1` |
| medium | behaviour or UI that users see; a public interface (API, CLI, config or file format that others rely on); a dependency, added or updated; documentation that states a decision, rule, purpose or constraint; a new architectural element; the rules and settings agents work under | `autonomy:2` |
| low | everything else, including documentation that only follows the code or corrects a fact | `autonomy:3` |

A change whose merge deploys to production gets at most `autonomy:2`.

When the human says an issue is ready, the agent gives it the highest level its change risk allows, or the lower one the human names. The review derives the change risk again from the change itself. When the work or the review shows a higher risk, the agent lowers the level to match, with a comment saying why. When the risk rises to high, there is no approved plan yet, so the agent stops and moves the issue back to `backlog` with `needs-info` instead. An agent never raises a level; the human may, up to what the change risk allows.

**Claiming** an issue moves it to `in-progress`, before any work on it.

## Frontier

The frontier of a parent issue is its open children in `ready` with no open blocker, first by rank, then oldest. An agent takes an issue from it when the human, or a session leading the agent, assigns it that issue or the frontier.

## Closing a feature

When every sub-issue of a spec is closed:

1. **Harvest.** Read the spec and every sub-issue with its comments, and carry over what still matters into the repository's lasting docs, as its `AGENTS.md` says.
2. **Close** the spec with reason `completed` and a comment naming the harvest commit.

Closed issues stay readable in the tool; nothing is deleted.
