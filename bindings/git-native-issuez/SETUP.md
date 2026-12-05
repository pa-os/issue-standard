# Setup: git-native-issuez

Step 4 of [ADOPTING.md](../../ADOPTING.md). Run every step in the same shell, from the root of the adopting repository. Each step ends on a check; move on once it passes.

1. **Confirm the standard is at hand.**

   Check: `test -f "$ISSUE_STANDARD/standard/issue-standard.md"` succeeds. If it fails, run step 1 of `ADOPTING.md` again in this shell.

2. **Install `git-issue`** on the PATH, as its [README](https://github.com/EuroZig/git-native-issuez) describes.

   Check: `git issue version` prints a version.

3. **Copy the binding's files** and set the standard's workflow states:

   ```sh
   BINDING="$ISSUE_STANDARD/bindings/git-native-issuez/template"
   mkdir -p docs/agents
   cp "$BINDING/docs/agents/issue-tracker.md" docs/agents/
   git config -f .gitissuez issue.workflowStates backlog,ready,in-progress,review
   ```

   The last line works whether or not `.gitissuez` exists yet.

   Check: `git config -f .gitissuez issue.workflowStates` prints `backlog,ready,in-progress,review`, and `test -f docs/agents/issue-tracker.md` succeeds.

4. **Register the MCP server** for everyone who clones the repository:

   ```sh
   git issue mcp install --scope project
   ```

   Claude Code asks each person to approve the server the first time they open the repository.

   Check: `grep -q '"git-issue"' .mcp.json` succeeds.

The files to commit in step 6 of `ADOPTING.md`: `.gitissuez` and `.mcp.json`.
