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

3. **Point agents at the standard** in the instructions file your agents load, such as `AGENTS.md` or `CLAUDE.md`. If that file already has a section on issues or an issue tracker, delete that section, but keep any rules in it for how the work is done: they belong to the working agreement named below. Then append the standard's section, and a line for each add-on you copied:

   ```sh
   AGENT_INSTRUCTIONS=AGENTS.md   # the file your agents load -> use CLAUDE.md for Claude
   cat "$ISSUE_STANDARD/standard/AGENTS-snippet.md" >> "$AGENT_INSTRUCTIONS"
   echo '- `docs/agents/wayfinding.md`: how `/wayfinder` maps are kept as issues.' >> "$AGENT_INSTRUCTIONS"   # only with the wayfinding add-on
   echo '- `docs/agents/triage-labels.md`: what each role of `/triage` is under the standard.' >> "$AGENT_INSTRUCTIONS"   # only with the triage-labels add-on
   ```

   Check: the file has exactly one section about issues, the `## Issues` section that lists `issue-standard.md`, `issue-tracker.md` and every add-on you copied.

   Name the repository's working agreement in the same file: the rules for when an issue is ready, what the human decides, how a change is reviewed and when it may merge. The standard leaves these open.

   Check: the file names the working agreement, or states those rules itself.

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
