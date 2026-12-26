# How to check a restart

**26 December 2026** · [Public Agent Runtime at `e240421`](https://github.com/ChanterAi/chanter-agent-runtime/tree/e240421adec1cc11daa14e512ad9119140001b51) · Linux x86-64 · Node.js 24.24.0 · npm 11.21.3

The important number in this test is **one**. A worker saves a result and exits. A new Node process submits the same job against the same directory. The test checks that the new worker returns the original output and that the local adapter has still run exactly once.

## Run the three replay cases

Use a fresh checkout with Git, Node.js and npm. The tests use temporary local files. They need no CHANTER account, model key or publishing credentials.

```sh
git clone https://github.com/ChanterAi/chanter-agent-runtime.git
cd chanter-agent-runtime
git checkout --detach e240421adec1cc11daa14e512ad9119140001b51
npm ci --ignore-scripts
npm run build
node --test --test-name-pattern="restart replay" dist/tests/durableIdempotencyStore.test.js
```

| Request after restart | Expected outcome |
| --- | --- |
| [Same job, same key](https://github.com/ChanterAi/chanter-agent-runtime/blob/e240421adec1cc11daa14e512ad9119140001b51/tests/durableIdempotencyStore.test.ts#L367-L388) | Return the stored output. The adapter call count stays at one. |
| [Changed caption](https://github.com/ChanterAi/chanter-agent-runtime/blob/e240421adec1cc11daa14e512ad9119140001b51/tests/durableIdempotencyStore.test.ts#L390-L404) | Reject the changed payload before calling the adapter. |
| [Changed account, workspace, provider or key](https://github.com/ChanterAi/chanter-agent-runtime/blob/e240421adec1cc11daa14e512ad9119140001b51/tests/durableIdempotencyStore.test.ts#L406-L441) | Reject the mismatch without calling the adapter again. |

[GitHub Actions ran all three cases](https://github.com/ChanterAi/ChanterAi/actions/runs/51987948980) on Linux with Node.js 24.24.0. All three passed with zero skips. The [workflow](https://github.com/ChanterAi/ChanterAi/blob/main/.github/workflows/replay.yml) checks the test count as well as the exit code.

The three cases cover a **completed local operation**. A remote service might accept a request just before a worker crashes, leaving no saved confirmation. That case needs a separate check of the external state.

## Wider checks on the same revision

The [Linux run](https://github.com/ChanterAi/ChanterAi/actions/runs/51987948980) used the public [`fix/posix-approval-roots`](https://github.com/ChanterAi/chanter-agent-runtime/tree/e240421adec1cc11daa14e512ad9119140001b51) revision. It confirmed the original [test tree](https://github.com/ChanterAi/chanter-agent-runtime/tree/eea849b7e7e5bae8c5e96465df14e13a318b9c3d/tests) before building. Run these commands from the same directory after building.

```sh
node --test --test-reporter=tap dist/tests/approvalGates.test.js dist/tests/durableIdempotencyStore.test.js dist/tests/durableEndToEndMissionProof.test.js
node --test --test-reporter=tap 'dist/tests/**/*.test.js'
```

| Public test file | [Before](https://github.com/ChanterAi/chanter-agent-runtime/tree/eea849b7e7e5bae8c5e96465df14e13a318b9c3d) | [After](https://github.com/ChanterAi/ChanterAi/actions/runs/51987948980/job/160739282738) |
| --- | ---: | ---: |
| [Approval gates](https://github.com/ChanterAi/chanter-agent-runtime/blob/e240421adec1cc11daa14e512ad9119140001b51/tests/approvalGates.test.ts) | 15/15 | 15/15 |
| [Durable store](https://github.com/ChanterAi/chanter-agent-runtime/blob/e240421adec1cc11daa14e512ad9119140001b51/tests/durableIdempotencyStore.test.ts) | 23/24 | 24/24 |
| [End-to-end mission](https://github.com/ChanterAi/chanter-agent-runtime/blob/e240421adec1cc11daa14e512ad9119140001b51/tests/durableEndToEndMissionProof.test.ts) | 0/5 | 5/5 |
| **Three files** | **38/44** | **44/44** |

The initial local run stopped six times with `APPROVAL_INVALID_PATH`. Node's Windows path parser also treats `/tmp/repo` as absolute. The validator used that parser on Linux and rejected a canonical POSIX path. The [one-file fix](https://github.com/ChanterAi/chanter-agent-runtime/commit/e240421adec1cc11daa14e512ad9119140001b51) uses native rules for native paths and preserves Windows drive and UNC handling.

Both the isolated Linux run and GitHub Actions passed **688/688** tests across 29 files, with no failures, cancellations, skips or pending cases. The 44 checks include the three restart cases and are part of the 688. These counts apply to the pinned public revision only.

## Internal build

These are first-party observations from the CHANTER OS development environment on **26 December 2026**. The public repositories are selected snapshots. The commands above only exercise the public runtime.

| Observation | Evidence and scope |
| --- | --- |
| Git operations | At 17:52 UTC the mission ledger held four verified outcomes, two local and two remote. Each operation had a human grant to create one new Git reference in a reserved sandbox namespace. Verification required reading the reference back. |
| Recovery | One of the four missions needed recovery and reached a verified outcome. Across the four missions the ledger recorded five action attempts. The sample is too small to estimate reliability. |
| Runtime consistency | At 17:51 UTC all 49 MCP tool declarations matched across source, build and the connected process. This checks which tools the server exposes. It says nothing about whether each tool succeeds. |
| Work in progress | An isolated worker review exercised 21 checks around creating files, including changes to scope and conflicts with existing files. This was a review of a proposed change. Activation and full system acceptance remain separate steps. |

### What counts as a verified Git operation?

In this sandbox, the only permitted change is to create a new reference at the repository’s current commit. An existing reference cannot move. A second read checks the actual result.

```mermaid
flowchart TD
    A["Proposed Git reference"] --> B{"Signed approval for this change?"}
    B -->|No| C["Wait for approval"]
    B -->|Yes| D["Create one reference"]
    D --> E{"Independent read matches?"}
    E -->|Yes| F["Record verified outcome"]
    E -->|Unclear| G["Resolve the discrepancy before closing"]
```

These are development checks. Production readiness remains unverified.
