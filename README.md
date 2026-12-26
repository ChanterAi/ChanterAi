# CHANTER OS

I'm building a control layer for AI agents. People decide which actions need approval. The system keeps a record of what ran, what changed and what still needs attention.

### A worker restarts. Should it run the job again?

Imagine scheduling a video and losing the connection before you see a confirmation. Clicking publish again could create a duplicate.

The runtime checks for a saved result first. If a worker stopped mid-action and the outcome is unclear, it holds the job for review.

[Run the restart example](https://github.com/ChanterAi/ChanterAi/blob/main/verification.md) · [Read the assertions](https://github.com/ChanterAi/chanter-agent-runtime/blob/eea849b7e7e5bae8c5e96465df14e13a318b9c3d/tests/durableIdempotencyStore.test.ts#L367-L441)

### Public components

| Start here | What you can inspect |
| --- | --- |
| [Agent Runtime](https://github.com/ChanterAi/chanter-agent-runtime) | How a task moves from a plan to approval, execution and a recorded result. |
| [Operator](https://github.com/ChanterAi/chanter-Operator) · [MCP Server](https://github.com/ChanterAi/chanter-mcp-server/blob/main/docs/CHANTER_MCP_SERVER.md) | How tools propose work and a person reviews it. |
| [SafeCommit](https://github.com/ChanterAi/chanter-SafeCommit) · [Memory Vault](https://github.com/ChanterAi/chanter-memory-vault) | Review an agent’s report against a Git diff. Separately, approve what goes into long-term memory. |
| [AutoPoster](https://github.com/ChanterAi/chanter-auto-poster) | A publishing workflow that separates scheduling a release from confirming it went live. |

### Build notes · 26 December 2026

**Public code.** All three restart cases passed on Linux. Across three test files, 38 of 44 checks passed. Six stopped while validating the repository path for approval. [Reproduce the results](https://github.com/ChanterAi/ChanterAi/blob/main/verification.md#wider-checks-on-the-same-revision).

**Internal build.** The system verified four Git operations in local and remote sandboxes. One required recovery. [See what we measured](https://github.com/ChanterAi/ChanterAi/blob/main/verification.md#internal-build).

[chanterr.com](https://www.chanterr.com/)
