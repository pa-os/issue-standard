# Moving existing issues: git-native-issuez

Step 5 of [ADOPTING.md](../../ADOPTING.md), for a repository that already tracks issues elsewhere. Run every step from the root of the adopting repository. Each step ends on a check; move on once it passes.

From GitHub, Gitea or Forgejo, `git issue import` copies the open issues with their comments. From any other tool, create each issue with `git issue create`, in the order step 5 of `ADOPTING.md` gives, then continue with step 2 below.

1. **Preview, then import:**

   ```sh
   git issue import github:<owner>/<repo> --dry-run
   git issue import github:<owner>/<repo>
   ```

   For Gitea or Forgejo, use `gitea:<owner>/<repo>` or `forgejo:<owner>/<repo>`.

   Check: `git issue ls` lists every open issue the preview showed.

2. **Triage the moved issues.** A moved issue has no workflow state, so it counts as `backlog`. Give each one a triage label:

   ```sh
   git issue ls --workflow backlog
   git issue edit <id> --add-label needs-triage
   ```

   Check: every issue that `git issue ls --workflow backlog` lists also appears in `git issue ls --label needs-triage` or `git issue ls --label needs-info`.

3. **Rebuild the structure** that the move did not carry. Label each spec, then link its sub-issues and their blockers:

   ```sh
   git issue edit <spec-id> --add-label spec
   git issue edit <sub-issue-id> --parent <spec-id> --blocked-by <blocker-id>
   ```

   Check: every spec carries `spec`, and every sub-issue names its parent and its blockers.

4. **Check the links.**

   Check: `git issue ls --problems` prints nothing, so no parent or blocker is missing or loops back.
