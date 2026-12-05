# Binding: git-native-issuez

The issue standard in [git-native-issuez](https://github.com/EuroZig/git-native-issuez) (`git issue`): issues are git refs (`refs/issues/*`), shared with `git issue sync origin`, optionally mirrored to a forge through `.gitissuez`, and the same on every branch and worktree. Agents use its MCP server.

- [SETUP.md](SETUP.md): set the binding up in a repository.
- [MOVING-ISSUES.md](MOVING-ISSUES.md): move issues over from GitHub, Gitea, Forgejo or another tool.
- [template/](template/): the files that setup copies into the repository.
