# issue-standard

My standard for organising and working a repository's issues, for humans and AI agents alike. It is independent of the tool that holds the issues. Every repository that adopts it uses the same workflow states, labels and rules. An agent that knows the standard can work issues in any of those repositories.

This page gives an overview. The full rules are in [standard/issue-standard.md](standard/issue-standard.md).

## Workflow

Each open issue is in exactly one of four workflow states:

```mermaid
stateDiagram-v2
    direction LR
    state "in-progress" as in_progress
    [*] --> backlog: created
    backlog --> ready: refined
    ready --> in_progress: claimed
    in_progress --> review: pull request
    review --> in_progress: blocking finding or returned
    in_progress --> backlog: not ready after all
    review --> backlog: risk rose to high
    review --> [*]: merged and verified
```

- **backlog**: the issue exists but is not yet ready to work on.
- **ready**: the issue is refined, the human has said it is ready, and it has an autonomy level. It can be worked.
- **in-progress**: someone has claimed the issue. Claiming comes before any work, so two agents never work the same issue.
- **review**: a pull request is open. The label `needs:acceptance` marks one that has passed its review and waits for the human.

An issue goes back to `backlog` only on new evidence that it is not ready after all, and only when the agent cannot answer the question itself. An agent does this on an `autonomy:3` issue; on any other the question goes to the human and the issue stays `in-progress`, unless its change risk rises to high.

Done is not a workflow state. A finished issue is closed with reason `completed` and the commit that fixed it. An issue that will not be done is closed with reason `wontfix` and a comment saying why. Closed issues are never deleted.

## Triage labels

An issue carries exactly one triage label at a time. Its workflow state decides which one:

| State | Triage label |
| --- | --- |
| `backlog` | `needs-triage` (not looked at yet) or `needs-info` (waiting for an answer) |
| `ready`, `in-progress`, `review` | the autonomy level: `autonomy:1`, `autonomy:2` or `autonomy:3` |

When an issue moves to `ready`, its triage label is replaced by an autonomy level. The state change and the label change happen in one write.

## Autonomy levels

The autonomy level says how far an agent may work on the issue on its own:

| Level | The agent | The human |
| --- | --- | --- |
| `autonomy:1` (least) | as at `autonomy:2`, on a plan approved before the issue is `ready` | approves the plan, then accepts the change |
| `autonomy:2` | claims, implements, verifies, opens the pull request, has it reviewed | accepts the change: merges, or tells an agent to |
| `autonomy:3` (most) | as at `autonomy:2`, then merges and closes | is not asked, unless the review leaves a serious finding unproven |

At every level, the review is done by agents that did not build the change.

The **change risk** sets the highest level an issue may have: high risk allows `autonomy:1`, medium `autonomy:2`, low `autonomy:3`. [The standard](standard/issue-standard.md#autonomy-levels) lists what counts as which. The human may name a lower level. An agent lowers the level when the work turns out riskier than thought, and explains why in a comment; it never raises it. When the risk rises to high, the issue goes back to `backlog` for a plan.

Until 2026-12-21 the numbers ran the other way. A repository that adopted the standard before then follows [Updating from before 2026-12-21](ADOPTING.md#updating-from-before-2026-12-21).

## Specs, sub-issues and the frontier

A feature is a **spec**: an issue labelled `spec` whose description holds the specification. Because a spec is itself an issue, the feature's work lives in its **sub-issues**: its child issues. Each sub-issue has a **rank**, its place in the sequence the sub-issues are to be worked in, and may be blocked by other issues.

The **frontier** is the work an agent can take next. It contains the open sub-issues in `ready` that have no open blocker, first by rank, then oldest first.

```mermaid
flowchart TB
    spec["<b>spec</b><br/>CSV export"]
    t1["1 · schema<br/>closed"]:::closed
    t2["2 · writer<br/>ready"]:::frontier
    t3["3 · CLI flag<br/>ready"]
    t4["4 · docs<br/>backlog"]
    spec --- t1 & t2 & t3 & t4
    t1 -. blocks .-> t2
    t2 -. blocks .-> t3
    classDef frontier fill:#cdeccd,stroke:#2a7a2a,color:#000
    classDef closed fill:#e6e6e6,stroke:#999,color:#555
```

In this example only sub-issue 2 is on the frontier. Its blocker, sub-issue 1, is closed. Sub-issue 3 is still blocked by sub-issue 2, and sub-issue 4 is not ready yet.

An agent takes sub-issues from the frontier when the human, or a session leading the agent, assigns them.

When every sub-issue of a spec is closed, the feature ends in two steps:

1. **Harvest**: carry what still matters from the spec and its sub-issues into the repository's lasting documentation.
2. **Close** the spec, with a comment naming the harvest commit.

## Add-ons

- [Wayfinding](add-ons/wayfinding.md): runs Matt Pocock's [`wayfinder` skill](https://github.com/mattpocock/skills/tree/main/skills/engineering/wayfinder) on the standard. It plans a large, uncertain effort as a map whose sub-issues are decisions.
- [Triage labels](add-ons/triage-labels.md): runs Matt Pocock's [`triage` skill](https://github.com/mattpocock/skills/tree/main/skills/engineering/triage) on the standard. It says what each of the skill's roles is as a triage label, an autonomy level or a close reason.

## Bindings

A binding maps the standard onto one issue tool.

- [git-native-issuez](bindings/git-native-issuez/README.md): issues stored as git refs.
- [GitHub](bindings/github/README.md): issues on GitHub, worked with the `gh` CLI.

To bind another tool, write a `docs/agents/issue-tracker.md` that says how each operation of the standard is done in that tool, a `SETUP.md` playbook, and a `MOVING-ISSUES.md` playbook.

## Adopting it

Follow the playbook in [ADOPTING.md](ADOPTING.md).
