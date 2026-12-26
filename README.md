# CHANTER OS

I'm building a control layer for AI agents. People decide which actions need approval. The system keeps a record of what ran, what changed and what still needs attention.

### A worker restarts. Should it run the job again?

You upload a video. The connection drops before you see confirmation. Retrying could publish it twice.

In the [local example](https://github.com/ChanterAi/ChanterAi/blob/main/verification.md), two workers handle the same request in sequence. The second returns the saved result. **The adapter runs once.** If the first worker stops mid-action and leaves the outcome unclear, [the runtime blocks an automatic retry](https://github.com/ChanterAi/chanter-agent-runtime/blob/e240421adec1cc11daa14e512ad9119140001b51/tests/durableIdempotencyStore.test.ts#L519-L546).

[44/44 checks on GitHub Actions](https://github.com/ChanterAi/ChanterAi/actions/runs/51987948980) · [Run locally](https://github.com/ChanterAi/ChanterAi/blob/main/verification.md) · [Read the assertions](https://github.com/ChanterAi/chanter-agent-runtime/blob/e240421adec1cc11daa14e512ad9119140001b51/tests/durableIdempotencyStore.test.ts#L367-L441)

### Public components

| Start here | What you can inspect |
| --- | --- |
| [Agent Runtime](https://github.com/ChanterAi/chanter-agent-runtime/tree/e240421adec1cc11daa14e512ad9119140001b51) | How a task moves from a plan to approval, execution and a recorded result. |
| [Operator](https://github.com/ChanterAi/chanter-Operator) · [MCP Server](https://github.com/ChanterAi/chanter-mcp-server/blob/main/docs/CHANTER_MCP_SERVER.md) | How tools propose work and a person reviews it. |
| [SafeCommit](https://github.com/ChanterAi/chanter-SafeCommit) · [Memory Vault](https://github.com/ChanterAi/chanter-memory-vault) | Compare a report with a Git diff or review a proposed memory before saving it. |
| [AutoPoster](https://github.com/ChanterAi/chanter-auto-poster) | A publishing workflow that separates scheduling a release from confirming it went live. |

### Build notes · 26 December 2026

**Public code.** A [path handling fix](https://github.com/ChanterAi/chanter-agent-runtime/commit/e240421adec1cc11daa14e512ad9119140001b51) brought the Linux approval and recovery checks from 38/44 to 44/44. The [full suite](https://github.com/ChanterAi/ChanterAi/actions/runs/51987948980/job/160739282738) passed all 688 tests with zero skips. [Reproduce the results](https://github.com/ChanterAi/ChanterAi/blob/main/verification.md#wider-checks-on-the-same-revision).

**Internal build.** CHANTER verified four Git operations in local and remote sandboxes. One required recovery. [See what we measured](https://github.com/ChanterAi/ChanterAi/blob/main/verification.md#internal-build).

[Website](https://www.chanterr.com/) · [Verification runs](https://github.com/ChanterAi/ChanterAi/actions/workflows/replay.yml)
