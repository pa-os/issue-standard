# Setup: GitHub

Step 4 of [ADOPTING.md](../../ADOPTING.md). Run every step in the same shell, from the root of the adopting repository. Each step ends on a check; move on once it passes.

1. **Confirm the standard is at hand.**

   Check: `test -f "$ISSUE_STANDARD/standard/issue-standard.md"` succeeds. If it fails, run step 1 of `ADOPTING.md` again in this shell.

2. **Install `gh`** as its [README](https://github.com/cli/cli#installation) describes, and log in with an account that may write to the repository (`gh auth login`).

   Check: `gh --version` prints 2.94.0 or later (the first with `--parent` and `--blocked-by`), `gh repo view --json viewerPermission --jq .viewerPermission` prints `WRITE`, `MAINTAIN` or `ADMIN`, and `gh repo view --json hasIssuesEnabled --jq .hasIssuesEnabled` prints `true`.

3. **Copy the binding's file:**

   ```sh
   BINDING="$ISSUE_STANDARD/bindings/github/template"
   mkdir -p docs/agents
   cp "$BINDING/docs/agents/issue-tracker.md" docs/agents/
   ```

   Check: `test -f docs/agents/issue-tracker.md` succeeds.

4. **Create the standard's labels.** `--force` updates a label that already exists:

   ```sh
   gh label create backlog --force --description "Workflow state: not yet ready to work on"
   gh label create ready --force --description "Workflow state: refined, can be worked"
   gh label create in-progress --force --description "Workflow state: claimed"
   gh label create review --force --description "Workflow state: a pull request is open"
   gh label create needs-triage --force --description "Triage: not looked at yet"
   gh label create needs-info --force --description "Triage: waiting for an answer"
   gh label create autonomy:1 --force --description "Autonomy, least: the human approves the plan and accepts the change"
   gh label create autonomy:2 --force --description "Autonomy: the human accepts the change"
   gh label create autonomy:3 --force --description "Autonomy, most: the agent alone"
   gh label create needs:acceptance --force --description "Reviewed, waits for the human to accept the change"
   gh label create spec --force --description "The issue's description is a feature's spec"
   gh label create wontfix --force --description "Closed and will not be done"
   ```

   Check: `gh label list --limit 100 --json name --jq '.[].name'` lists all twelve.

The binding adds no file to commit in step 6 of `ADOPTING.md` beyond `docs/agents/`.
