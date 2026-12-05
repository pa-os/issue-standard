# Wayfinding

An optional add-on to the issue standard (`issue-standard.md`), for `/wayfinder`: a huge, foggy effort planned as a map of decision tickets.

- **Map**: an issue labelled `wayfinder:map`; its description holds Notes, Decisions so far and Fog.
- **Child ticket**: a child issue of the map, created in `backlog`, the question in its description, its type as a label `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling` or `wayfinder:task`, and its blockers.
- **Frontier**: the map's frontier, as the standard defines it. Wayfinder tickets carry no autonomy level: their type says whether they are AFK or HITL.
- **Claim**: move the ticket to `in-progress` before any work; a write that fails because the ticket changed means someone else claimed it.
- **Resolve**: comment the answer under an `## Answer` heading, close the ticket with reason `completed`, then comment on the map with the gist and the ticket's ID.
