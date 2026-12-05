# issue-standard

How a repository's issues are organised and worked, whatever tool holds them, so that agents and humans work issues the same way in every repository.

## The standard

- **Workflow states**: `refinement`, `backlog`, `in-progress`, `review`. Done is a closed issue.
- **Triage**: an issue carries one triage label at a time. `needs-triage` and `needs-info` are labels in `refinement`. A ready issue carries its autonomy level instead, from `backlog` until it closes; `autonomy:2` unless the human names another. `wontfix` closes the issue with reason `wontfix`.
- **Autonomy levels**: `autonomy:1`, the agent works alone until done, merging its own pull request; `autonomy:2`, the agent implements and the human signs off on the pull request; `autonomy:3`, human and agent together on each step. An agent may raise the level, only the human lowers it.
- **Features**: a spec is a parent issue labelled `spec`, with the same workflow states and triage labels as any issue; its tickets are child issues ordered by blockers. A feature ends by harvesting what still matters into the repository's docs and closing the spec; nothing is deleted.

The full rules are in [standard/issue-standard.md](standard/issue-standard.md).

## Add-ons

- [Wayfinding](add-ons/wayfinding.md): a huge, foggy effort planned as a map of decision tickets, for `/wayfinder`.

## Bindings

A binding says how the standard's operations are done in one tool, in a `docs/agents/issue-tracker.md` of its own, plus the tool's setup.

- [git-native-issuez](bindings/git-native-issuez/README.md)

A new binding maps each of these: labels; one workflow state per issue (a tool without such a field keeps it as a label of its own, one at a time); child issues; blockers; order; comments; closing with a reason and the fixing commit; and the frontier query. Where the tool can, a write fails if the issue changed since it was read.

## Adopting it in a repository

1. Copy `standard/`, and any add-on the repository uses, into its `docs/agents/`.
2. Follow the setup of the binding for the repository's tool.
3. If the repository already tracks issues elsewhere, move the open ones over: a spec first, then its tickets blockers first, so their blockers name real IDs.
