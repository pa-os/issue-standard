# Moving existing issues: GitHub

Step 5 of [ADOPTING.md](../../ADOPTING.md), for a repository that already tracks issues. Run every step from the root of the adopting repository. Each step ends on a check; move on once it passes.

Issues already on GitHub stay where they are; start with step 1. From any other tool, create each issue with `gh issue create`, in the order step 5 of `ADOPTING.md` gives, then continue with step 1.

1. **Triage the open issues.** An open issue without a workflow state counts as `backlog`. Give each one the state and a triage label:

   ```sh
   gh issue list --state open --limit 1000 --search "-label:backlog -label:ready -label:in-progress -label:review"
   gh issue edit <number> --add-label backlog,needs-triage
   ```

   Check: the `gh issue list` command above prints no issue.

2. **Rebuild the structure.** Label each spec, then link its sub-issues and their blockers:

   ```sh
   gh issue edit <spec> --add-label spec
   gh issue edit <sub-issue> --parent <spec> --add-blocked-by <blocker>
   ```

   Check: every spec carries `spec`, and `gh issue view <sub-issue> --json parent,blockedBy` names the parent and the blockers of every sub-issue.

3. **Put each spec's sub-issues in rank order**, as `docs/agents/issue-tracker.md` describes under Rank.

   Check: `gh issue view <spec> --json subIssues --jq '.subIssues[].number'` prints the sub-issues in the sequence they are to be worked in.
