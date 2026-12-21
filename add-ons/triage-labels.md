# Triage labels

An optional add-on to the issue standard (`issue-standard.md`) for Matt Pocock's [`triage` skill](https://github.com/mattpocock/skills/tree/main/skills/engineering/triage), which reads this file to learn what its roles are called here. The rules for triage labels and autonomy levels are in the standard; this file only says what each role of the skill is under them.

| State role in the skill | An issue has it when | To apply it |
| --- | --- | --- |
| `needs-triage` | it is open and carries `needs-triage` | put it in `backlog` with `needs-triage`; an issue that has left `backlog` goes back only as the standard says under Workflow states |
| `needs-info` | it is open and carries `needs-info` | put it in `backlog` with `needs-info` |
| `ready-for-agent` | it is open and carries an autonomy level | once its description meets the standard's conditions for `ready` and the human says it is ready, move it to `ready` with the highest level its change risk allows, or the lower one the human names |
| `ready-for-human` | never: the standard has no level for work a human does alone | keep it in `backlog` with `needs-info` and a comment saying that the human does this work; it then has the role `needs-info` |
| `wontfix` | it is closed with reason `wontfix` | close it with reason `wontfix` and a comment saying why, the way `issue-tracker.md` gives for the tool |

- Applying a role replaces the triage label the issue carried, in the same write as the change of workflow state, as the standard says. An issue so carries one state role at a time.
- **Unlabeled** in the skill: an open issue with neither `needs-triage`, `needs-info` nor an autonomy level.
- **Ready for agents to pick up**: the issues in `ready` that carry an autonomy level, whichever it is, and have no open blocker. One in `in-progress` or `review` is already claimed.
- An issue whose labels fit no row (a triage label outside `backlog`, an autonomy level in `backlog`, two triage labels) breaks the standard: tell the maintainer before you change it.
- The skill's outcome "already implemented" closes with reason `wontfix` too.
- Write no `.out-of-scope/` files: the closing comment holds the reason, and a rejection worth keeping is recorded as the repository's `AGENTS.md` says decisions are.
- The skill's category roles `bug` and `enhancement` are labels of the same names; the standard does not use them.
