# A2xx PR stack repair plan

**Completed:** 42 consecutive stage commits now each have one immediate predecessor, with no merge commits or prerequisite bundles. Final tip: `af087ca7`. Its Git tree exactly matches `e6242159`. All 21 validation commands passed. Canonical branches and worktrees are updated, old tips are backed up, and code branches remain local. See the [updated branch ledger](A2xx-stage-branches).

Repair the local stage branches into one linear PR stack rooted at `imx51-gpu-additions` (`4526990e`). Each implementation PR will target exactly one preceding stage branch. Preserve the combined production tree at `e6242159`; this is a branch-organization change, not new GPU implementation work.

1. **Preserve the current state.** Record all stage tips and create backup refs before changing branches. Use an isolated worktree and preserve unrelated working-tree changes and uncommitted test harnesses.
2. **Choose one stage order.** Order prerequisite implementations before their consumers, including MOVA/loops before relative addressing and derivative execution before dependent gradient queries. Give every stage one explicit predecessor. F01/F04 remain qualification records without empty PRs; Z01 remains the final audit rather than a duplicate aggregate PR.
3. **Rebuild the stack.** Replay each stage's production delta onto its predecessor, reusing the validated integration conflict resolutions. Include corrections in their owning stages, and place cross-stage fixes after all required prerequisites. Remove the need for merge-based prerequisite bundles. Keep each review diff near the original size, ideally below 500 changed lines, and commit no tests.
4. **Verify equivalence and reviewability.** Require the final production tree to match `e6242159` exactly. Check that the new history above the root has no merge commits, each declared base is an ancestor, and each PR diff contains only its intended stage changes. Run the existing local regression suites and production syntax checks against the rebuilt stack.
5. **Replace and document.** After verification, point the canonical stage branches at the rebuilt tips, reconcile their worktrees, and update the wiki ledger with the new tips, single bases, order and diff sizes. Retain backup refs for recovery. Keep code branches local; PR publication is separate.

```mermaid
flowchart LR
    Base[imx51-gpu-additions] --> A[Prerequisite stage A]
    A --> B[Prerequisite stage B]
    B --> C[Dependent stage]
    C --> Rest[Remaining stages]
    Rest --> Audit[Final equivalence audit]
```

Acceptance: one unambiguous base per implementation PR, no prerequisite merge bundles, small production-only review diffs, passing checks, and an unchanged final production tree.