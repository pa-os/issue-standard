# Binding: git-native-issuez

The issue standard in [git-native-issuez](https://github.com/EuroZig/git-native-issuez) (`git issue`): issues are git refs (`refs/issues/*`), shared with `git issue sync origin`, optionally mirrored to a forge through `.gitissuez`, and the same on every branch and worktree. Agents use its MCP server.

## Setup

1. Install `git-issue` on the PATH.
2. Copy everything under `template/` into the repository root, merging `AGENTS-snippet.md` into its `AGENTS.md` (replacing any earlier issue tracker section) and then deleting the snippet.
3. Run `git issue mcp install --scope project` and commit the `.mcp.json` it writes, with the copied files.
