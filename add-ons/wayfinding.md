# Wayfinding

An optional add-on to the issue standard (`issue-standard.md`) for Matt Pocock's [`wayfinder` skill](https://github.com/mattpocock/skills/tree/main/skills/engineering/wayfinder): a huge, foggy effort planned as a map whose sub-issues are decisions.

- **Map**: an issue labelled `wayfinder:map`; its description holds Notes, Decisions so far and Fog.
- **Sub-issue**: one decision of the map, created under it in `ready`, the question in its description, its type as a label `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling` or `wayfinder:task`, and its blockers.
- **Frontier**: the map's frontier, as the standard defines it. Wayfinder sub-issues carry no autonomy level: their type says whether they are AFK or HITL. The standard's conditions for `ready` do not apply to them either: one is ready once its question is stated.
- **Claim**: move the sub-issue to `in-progress` before any work; a write that fails because the sub-issue changed means someone else claimed it.
- **Resolve**: comment the answer under an `## Answer` heading, close the sub-issue with reason `completed`, then comment on the map with the gist and the sub-issue's ID.
