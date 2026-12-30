# Issue standard

The language of the issue standard: how a repository's issues are organised and worked, by humans and agents alike, whatever tool holds them.

## People

**Human**:
The person who owns the repository's decisions: says when an issue is **Ready**, gives **Acceptance** and is the only one who may raise an **Autonomy level**.
_Avoid_: User, owner, maintainer

**Agent**:
An AI coding agent working **Issues** under the standard, on its own or in a session with the **Human**.
_Avoid_: Bot, assistant

## Issues

**Issue**:
A unit of work in the issue tool, with a title, description, comments, labels, one **Workflow state**, and either **Open** or **Closed**.
_Avoid_: Task, item, card

**Spec**:
An **Issue** labelled `spec` whose description is the specification of a feature; the parent of its **Sub-issues**.
_Avoid_: Epic, PRD, feature issue

**Sub-issue**:
An **Issue** that is the child of another issue, its parent, with a **Rank** among its siblings and the **Blockers** it waits for. Because a **Spec** is itself an issue, a feature's work lives in the spec's sub-issues.
_Avoid_: Ticket, story, subtask, child task

**Blocker**:
An **Issue** that must close before the issue it blocks can be worked; a closed blocker no longer blocks.
_Avoid_: Dependency, prerequisite

**Rank**:
A **Sub-issue**'s place in the sequence in which its parent's sub-issues are to be worked. A preference, not a constraint: **Blockers** decide what may be worked, rank orders what they leave on the **Frontier**.
_Avoid_: Order, priority, sequence

## Workflow

**Workflow state**:
Where an **Open** issue stands in its work: `backlog`, `ready`, `in-progress` or `review`. Separate from whether the issue is **Open** or **Closed**.
_Avoid_: Status, state (alone), column

**Backlog**:
The first **Workflow state**: the issue exists but is not yet refined; it carries `needs-triage` or `needs-info`. An issue comes back to it only when all of it waits for the **Human**'s answer, or its **Change risk** rises to high.
_Avoid_: Refinement, triage, inbox

**Ready**:
The **Workflow state** of a refined issue that has an **Autonomy level** and may be **Claimed**; the commitment point. Not the same as being on the **Frontier**, which also requires no open **Blocker**.
_Avoid_: Todo, selected, groomed

**In-progress**:
The **Workflow state** of a **Claimed** issue being worked.
_Avoid_: Doing, active, started

**Review**:
The **Workflow state** of an issue whose pull request is open. "The review" is the check of the change by an **Agent** that did not build it, in a fresh context.
_Avoid_: In review, PR open

**Open** / **Closed**:
Whether an issue is still to be worked. A closed issue carries a **Close reason**; it is never deleted.

**Done**:
A **Closed** issue with **Close reason** `completed`; never a **Workflow state**.
_Avoid_: Done state, finished column

**Close reason**:
Why an issue closed: `completed`, with the commit that fixed it, or `wontfix`, with a comment saying why.

**Claim**:
Moving an issue to **In-progress** before any work on it, so no two **Agents** work the same issue.
_Avoid_: Assign, pick up, take

## Triage and autonomy

**Triage label**:
The one label that says what an issue needs next: `needs-triage` or `needs-info` in **Backlog**, its **Autonomy level** from **Ready** until it closes or goes back to **Backlog**.

**Autonomy level**:
How far an **Agent** works an issue on its own, from 1 (least) to 3 (most): `autonomy:1` the **Human** approves the plan and gives **Acceptance**, `autonomy:2` the **Human** gives **Acceptance**, `autonomy:3` agent alone. The **Change risk** sets the highest level allowed.
_Avoid_: Mode, permission level, trust level

**Change risk**:
How much a change can break: low, medium or high. It follows from what the change touches.
_Avoid_: Risk level, criticality, priority

**Fast checks**:
The checks a repository requires before every pull request. The review runs them again.
_Avoid_: Checks (alone), pipeline

**Blocking finding**:
A finding of the review that shows, with a proof someone else can check, that the change breaks what the **Issue** asks, a standing rule of the repository or basic quality. Any other finding is a **Remark**, whatever its severity.
_Avoid_: Serious finding, high-severity finding

**Remark**:
A finding of the review that is not blocking: the change can merge with it open.
_Avoid_: Nit, minor finding

**Acceptance**:
The **Human**'s yes to a reviewed change: they merge the pull request or tell an **Agent** in words to merge it.
_Avoid_: Sign-off, approval

**Frontier**:
The **Sub-issues** of a parent issue that can be worked next: **Open**, in **Ready**, with no open **Blocker**, first by **Rank**, then oldest.
_Avoid_: Ready set, ready work, next up, queue

**Harvest**:
Carrying what still matters from a finished **Spec** and its **Sub-issues** into the repository's lasting documentation, before the spec closes.
_Avoid_: Retro, archive, cleanup

## Extending the standard

**Binding**:
The mapping of the standard's operations onto one issue tool, kept in that repository's `docs/agents/issue-tracker.md`.
_Avoid_: Adapter, integration, plugin

**Add-on**:
An optional set of rules layered on the standard for one kind of work.
_Avoid_: Extension, module

## Wayfinding

**Map**:
An **Issue** labelled `wayfinder:map` that plans a large, uncertain effort; its **Sub-issues** are decisions still to be made.
_Avoid_: Roadmap, plan, epic

**Fog**:
What a **Map** does not yet know, listed in its description until **Sub-issues** resolve it.
_Avoid_: Unknowns, open questions

**Wayfinder type**:
The kind of a **Map**'s **Sub-issue**: `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling` or `wayfinder:task`. It replaces the **Autonomy level** and says whether the sub-issue is **AFK** or **HITL**.

**AFK**:
"Away from keyboard": a sub-issue an **Agent** works without the **Human**.

**HITL**:
"Human in the loop": a sub-issue worked in a session with the **Human**.

**Resolve**:
Answering a **Map**'s **Sub-issue**: the answer as a comment, the sub-issue closed `completed`, and its gist commented on the **Map**.
