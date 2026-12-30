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

An issue is ready when its description says what is wanted and why, the criteria it is checked against, edge and error cases included, what is out of scope, which decisions are made, and its change risk with the reason, and the human says it is ready. Where it applies, the description also holds:

- for a change users will see, examples of the new behaviour and its design;
- for an architecture decision, the text of the decision record;
- for a high change risk, and for `autonomy:1` at any risk, the plan, with a way to undo the change;
- for a new path for data to leave the system, which data goes where.

The human's "ready" approves them. Before it, an agent in a fresh context reads the description against the current default branch and lists what it would have to ask; the description answers each of those questions.

A blocking finding, or a change the human returns, sends the issue from `review` back to `in-progress`.

New evidence, most often found while an issue is `in-progress`, may raise a question the description does not answer. The agent decides it alone and records the decision, with its source, in the pull request description, unless it is one of the **questions for the human**:

- The issue cannot be met as written.
- The work needs something only the human can give, such as a secret, access or a purchase.
- The work needs a step that cannot be undone and that the approved plan does not contain.
- The work needs a deployment to production.
- The work needs a change to the rules and settings agents work under that the issue does not name.
- The work needs a push, merge, pull request, issue or comment in a repository the human has not opened to agents.
- A decision the issue does not name is hard to reverse, surprising without its context and a real trade-off.
- The change risk rises to high, so a plan is needed.
- A blocking finding is still open after three rounds of review.

On one of these the agent states four things: what stopped, the evidence, what it recommends and what waits. It finishes every part that does not depend on the answer.

- In a session with the human, it asks there.
- Otherwise the part that waits moves to an issue of its own in `backlog` with `needs-info`, whose description opens with the four.
- When the whole issue waits, it moves **back to `backlog`** itself with `needs-info`, the four in a comment. That write ends the claim.

Where instructions name these states by `status:` labels, `status:backlog` is `backlog`, `status:todo` is `ready`, `status:in_progress` is `in-progress`, `status:in_review` is `review`. Their `needs:god`, a question only the human can answer, is `needs-info`.

**Done** is a closed issue, never a workflow state: closed with reason `completed` and the commit that fixed it, once the work is merged and verified.

## Triage labels

An issue carries one triage label at a time:

- `needs-triage` or `needs-info` while in `backlog`.
- Its **autonomy level** (`autonomy:1`, `autonomy:2` or `autonomy:3`) from the moment it leaves `backlog` until it closes or goes back to `backlog`. An issue leaves `backlog` for `ready`.

An issue in `review` also carries `needs:acceptance` while the change waits for the human's acceptance, and loses it when it goes back to `in-progress` or `backlog`.

An issue that will not be done is closed with reason `wontfix` and a comment saying why.

A change of workflow state and a change of triage label are one write, which removes the label being replaced. Where the tool can, a write fails if the issue changed since it was read, instead of overwriting that change.

## Autonomy levels

The level says how far an agent works on its own, from 1 (least) to 3 (most). The agent working an issue follows its level from claim to close. At every level it claims the issue, implements and verifies it, opens a pull request once the repository's fast checks pass, moves the issue to `review`, and has the change reviewed by an agent that did not build it, in a fresh context. The fast checks are those the repository requires before every pull request. The levels differ in what the human does:

- **`autonomy:1`, human approves the plan and accepts the change.** As `autonomy:2`, on the plan in the description.
- **`autonomy:2`, human accepts the change.** Once the review is passed, the human accepts by merging the pull request or by telling an agent in words to merge it; the issue closes after the merge.
- **`autonomy:3`, agent alone.** Once the review is passed, the agent merges the pull request and closes the issue.

A review is passed only when:

- the fast checks pass, rerun by the review, and the pull request's pipeline, where it has one, is green;
- every criterion in the issue is met, each with its proof;
- the change stays inside what the issue asks, and the rules and settings agents work under change only where the issue names it;
- no blocking finding is open;
- the pull request description matches the last commit.

A finding is **blocking** when it shows that the change breaks one of these:

- what the issue asks;
- a standing rule of the repository: its agent instructions, coding standards, glossary or decision records;
- basic quality. The change has no defect that can be reproduced. Where the repository has automated tests, behaviour it adds or alters has a test that fails when that behaviour is broken, and an existing test keeps asserting what it did unless the issue changes the behaviour it covers. Every statement that describes the repository stays true; one that was already false does not block.

It shows this with a proof someone else can check: a failing test, a command with its output, or the quoted line of the issue or rule next to the line that breaks it. Every other finding is a remark: it goes into the pull request description, and the change can merge with it open. Severity decides neither. Where the repository has no automated tests, the pull request description says so. The review's result is a comment on the pull request.

The **change risk** sets the highest level an issue may have. The highest matching row counts, and a doubt between two rows goes to the higher one:

| Change risk | The change touches | Highest level |
| --- | --- | --- |
| high | authentication or authorization; a database's schema or data; money; a new path for data to leave the system; a step that cannot be undone | `autonomy:1` |
| medium | behaviour or UI that users see; a public interface (API, CLI, config or file format that others rely on); a dependency, added or updated; documentation that states a decision, rule, purpose or constraint; a new architectural element; the rules and settings agents work under | `autonomy:2` |
| low | everything else, including documentation that only follows the code or corrects a fact | `autonomy:3` |

A change whose merge deploys to production gets at most `autonomy:2`.

When the human says an issue is ready, the agent gives it the highest level its change risk allows, or the lower one the human names. The review derives the change risk again from the change itself. When the work or the review shows a higher risk, the agent lowers the level of the issue that holds the riskier work to match, with a comment saying why. A rise to high is also a question for the human, as Workflow states says: the part that needs the plan waits. Only the human raises a level.

**Claiming** an issue moves it to `in-progress`, before any work on it.

## Frontier

The frontier of a parent issue is its open children in `ready` with no open blocker, first by rank, then oldest. An agent takes an issue from it when the human, or a session leading the agent, assigns it that issue or the frontier.

## Closing a feature

When every sub-issue of a spec is closed:

1. **Harvest.** Read the spec and every sub-issue with its comments, and carry over what still matters into the repository's lasting docs, as its `AGENTS.md` says.
2. **Close** the spec with reason `completed` and a comment naming the harvest commit.

Closed issues stay readable in the tool; nothing is deleted.
