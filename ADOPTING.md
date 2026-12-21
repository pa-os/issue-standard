# Adopting the issue standard

Run every step in one shell, from the root of the repository that adopts the standard. Each step ends on a check; move on once it passes.

1. **Get the standard.**

   ```sh
   ISSUE_STANDARD=$(mktemp -d)
   git clone --depth 1 https://github.com/pa-os/issue-standard.git "$ISSUE_STANDARD"
   ```

   Check: `test -f "$ISSUE_STANDARD/standard/issue-standard.md"` succeeds.

2. **Copy the standard**, and each add-on you use, into the repository's agent docs:

   ```sh
   mkdir -p docs/agents
   cp "$ISSUE_STANDARD/standard/issue-standard.md" docs/agents/
   cp "$ISSUE_STANDARD/add-ons/wayfinding.md" docs/agents/   # only with the wayfinding add-on
   ```

   Check: `ls docs/agents` lists `issue-standard.md` and every add-on you chose.

3. **Point agents at the standard** in the instructions file your agents load, such as `AGENTS.md` or `CLAUDE.md`. If that file already has a section on issues or an issue tracker, delete that section. Then append the standard's section, and a line for each add-on you copied:

   ```sh
   AGENT_INSTRUCTIONS=AGENTS.md   # the file your agents load -> use CLAUDE.md for Claude
   cat "$ISSUE_STANDARD/standard/AGENTS-snippet.md" >> "$AGENT_INSTRUCTIONS"
   echo '- `docs/agents/wayfinding.md`: how `/wayfinder` maps are kept as issues.' >> "$AGENT_INSTRUCTIONS"   # only with the wayfinding add-on
   ```

   Check: the file has exactly one section about issues, the `## Issues` section that lists `issue-standard.md`, `issue-tracker.md` and every add-on you copied.

4. **Set up the binding** for your issue tool by following its `SETUP.md`, for example [git-native-issuez](bindings/git-native-issuez/SETUP.md).

   Check: the last check of that playbook passes.

5. **Move existing issues**, only if the repository already tracks issues elsewhere, by following the binding's `MOVING-ISSUES.md`, for example [git-native-issuez](bindings/git-native-issuez/MOVING-ISSUES.md). Create each spec before its sub-issues, and each blocker before the issues it blocks, so every reference points to an issue that exists.

   Check: the last check of that playbook passes.

6. **Commit** `docs/agents/`, the instructions file and the files the binding's `SETUP.md` lists:

   ```sh
   git add docs/agents "$AGENT_INSTRUCTIONS" <files listed by SETUP.md>
   git commit -m "Adopt the issue standard"
   ```

   Check: `git status --short` shows none of those files.

7. **Check with an agent.** Start a new agent session in the repository and ask which issues are in `backlog`.

   Check: the agent answers through the binding's issue tools, using the standard's workflow states.

## Updating from before 2026-12-21

Before 2026-12-21, `autonomy:1` meant the agent alone and `autonomy:3` meant the human on each step. Now `autonomy:3` is the agent alone. An issue that keeps its old label gets the opposite of what the human chose, so change the labels and the standard together, while no agent works in the repository.

1. **Tell which version the repository has.**

   Check: `grep 'autonomy:1.*agent alone' docs/agents/issue-standard.md` prints a line. If it prints nothing, the repository already has the new levels; stop here, because a second swap would undo the first.

2. **Swap the labels.** List the open issues with `autonomy:1` and those with `autonomy:3` before changing any. Then give the first list `autonomy:3` and the second `autonomy:1`, each in place of the old label. Issues with `autonomy:2` keep it.

   Check: the issues that now carry `autonomy:3` are exactly the first list, and those with `autonomy:1` the second.

3. **Replace the standard.** Run steps 1 and 2 of the playbook above. If the repository changed its copy of the standard, carry those changes over and swap the levels in them. Do the same in every other file that names a level, such as `docs/agents/issue-tracker.md`.

   Check: the command in step 1 prints nothing, and every line that `grep -rn 'autonomy:[13]' docs/agents` prints means the new levels.

4. **Check each level against the change risk** the standard now defines, and lower the ones that are too high.

   Check: no open issue has a higher level than its change risk allows.

5. **Commit** `docs/agents/`.
