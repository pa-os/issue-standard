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
   cp "$ISSUE_STANDARD/add-ons/triage-labels.md" docs/agents/   # only with the triage-labels add-on
   ```

   Check: `ls docs/agents` lists `issue-standard.md` and every add-on you chose.

3. **Point agents at the standard** in the instructions file your agents load, such as `AGENTS.md` or `CLAUDE.md`. If that file already has a section on issues or an issue tracker, delete that section. Then append the standard's section, and a line for each add-on you copied:

   ```sh
   AGENT_INSTRUCTIONS=AGENTS.md   # the file your agents load -> use CLAUDE.md for Claude
   cat "$ISSUE_STANDARD/standard/AGENTS-snippet.md" >> "$AGENT_INSTRUCTIONS"
   echo '- `docs/agents/wayfinding.md`: how `/wayfinder` maps are kept as issues.' >> "$AGENT_INSTRUCTIONS"   # only with the wayfinding add-on
   echo '- `docs/agents/triage-labels.md`: what each role of `/triage` is under the standard.' >> "$AGENT_INSTRUCTIONS"   # only with the triage-labels add-on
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

Before 2026-12-21, `autonomy:1` meant the agent alone and `autonomy:3` meant the human on each step. Now `autonomy:3` is the agent alone. An issue that keeps its old label gets the opposite of what the human chose, so change the labels and the standard together, while no agent works in the repository. The level where the human agreed to each step no longer exists; `autonomy:1` is the nearest.

1. **Tell which version the repository has.** If `autonomy-swap.txt` exists in the repository's root, an earlier update was interrupted: go on with step 2 and that file. Otherwise run `grep 'autonomy:1.*agent alone' docs/agents/issue-standard.md`. If it prints a line, the repository has the old levels. If it prints nothing, read how the repository's copy defines `autonomy:1`.

   Check: `autonomy-swap.txt` exists, or `autonomy:1` is the most autonomy in the repository's copy. If it is the least, find out whether the labels of the open issues were swapped when the copy was replaced (`git log docs/agents/issue-standard.md` shows when). If they were, stop here; if not, go on with step 2, but leave out the issues labelled since then: they already have the new meaning.

2. **Swap the labels.** Where the tool keeps issues in each clone, share them first, as `docs/agents/issue-tracker.md` says. Unless `autonomy-swap.txt` exists, write the open issues with `autonomy:1` and those with `autonomy:3` to it as two lists, before changing any label. List all of them, not only the tool's first page: `gh issue list` stops at 30 without `--limit`. Then give every issue on the first list `autonomy:3` and every issue on the second `autonomy:1`, each in place of the old label. Issues with `autonomy:2` keep it.

   Check: the issues that now carry `autonomy:3` are exactly the first list, and those with `autonomy:1` the second, apart from the issues left out in step 1.

3. **Replace the standard.** Commit the repository's copies of the standard, its add-ons and `docs/agents/issue-tracker.md` if git does not have their latest version. Then run steps 1 and 2 of the playbook above, which overwrite the standard and the add-ons. Take the binding's new files and labels too; for GitHub, repeat steps 3 and 4 of its [SETUP.md](bindings/github/SETUP.md). Carry over the changes the repository had made to its copies, and swap the levels in them. Do the same in every other file that names a level, and, where the binding brings none, in the labels' descriptions. Where the binding does not cover `needs:acceptance`, create the label if the tool needs that, and say in `docs/agents/issue-tracker.md` how it is set and removed.

   Check: every line that `git grep -n 'autonomy:[13]'` prints means the new levels.

4. **Check each open issue against the new standard.** Lower the levels that are higher than the change risk allows. Give `needs:acceptance` to each issue in `review` whose change has passed its review and waits for the human. Move an `autonomy:1` issue without an approved plan back to `backlog` with `needs-info`.

   Check: no open issue has a higher level than its change risk allows.

5. **Commit** every file you changed, share the issues again where the tool keeps them in each clone, and delete `autonomy-swap.txt`.

   Check: `git status --short` shows none of those files.
