---
role: current project state and continuation
author: Deepak Buddha
updated: 2026-12-08
authority: observed repository state; project.md owns acceptance
related: [AGENTS.md, project.md, apps/alpine-editor/AGENTS.md, bench/AGENTS.md, ARCHIVE.md]
stage: 1, evidence and stability
owner_checkpoint: pending, five normal working days after stability checks
---

# Current state

Goal: Deepak's daily-driver editor on a reusable, performance-first Alpine
GPUI. Follow project.md for the accepted scope and stage order.

Main at inspection: 2a9daca. #682 merged; main CI and the release build passed. M1 remains a limited baseline. The delivery automation is paused, and each screen session requires approval.

## Active work

- #666 at a41972d has green CI. On December 8, the clean-head positive, stale and wrong controls all produced their expected outcomes. Retained output: `/private/tmp/alpine-666-controls-a41972d-run4`. The run is diagnostic only; physical and typing qualification remain false, and the Metal timestamp hold is unchanged.
- The #671 code-bearing head d7913ca passed hosted CI and local editor tests (736 passed, three existing ignores); workspace clippy, formatting, policy and dependency checks also passed locally. A notes-only update follows that code head. Installed input behavior and matched physical idle/scroll evidence remain open.
- #672 at 7a44b93 has green CI. The installed unsaved-overlay journey and equivalent workspace/server load evidence remain open.
- #674 at 23643cd has green CI. The Finder/Open With and cold Dock journey remains open; Launch Services attempts returned `kLSNoExecutableErr`.
- Drafts #680 at 531f8a3 and #681 at 1878e6e have green CI. Final-head native quit journeys stopped before their assertions with `Metal device unavailable at Device stage`; keep both drafts until the current-head journeys pass.
- Maintain app-builder and the [case studies](<case studies/README.md>) alongside the six-stage delivery contract.
- The November 3 installed build at 3312df1 passed disposable edit/save/reopen. A post-quit UI query reopened the normal profile with conflicting recovered edits. Check exit by process identity after Quit and leave recovered work to its owner.
- #676's clean bf1b394 smoke passed edit/save/fresh-process reopen/quit through Launch Services with disposable data and no crash log. Cold Dock launch remains untested. Screen use has ended.

## Evidence and blockers

- The screen control run does not qualify presentation timing or replace the missing Metal timestamp. Native submissions still have zero qualified presentations.
- #671 needs the installed wheel, hit-testing, caret and input journey plus matched final-head idle/scroll rows. Missing or adverse physical measurements are not passes.
- #672 needs equivalent workspace and server load, memory and input responsiveness evidence. The unsaved overlay journey must use the final installed head.
- #674 needs the isolated Open With and Dock launch journey on its final installed head.
- #680 and #681 need the first-Quit, Save As, deliberate second-Quit and restart-recovery journeys on their final heads. Prior Metal initialization failures did not exercise these assertions; do not retry the same failed path without a changed condition.
- Semantic typing analysis cannot yet qualify intended text and caret. Repeated runs cannot fix this implementation gap.
- Open-repo previously gave Zed a folder plus file and Alpine only a file. Comparable workspace loading and server-memory claims remain unqualified.
- Historical launch medians: idle 283.351 ms and 50 MiB open 425.871 ms, below the retained 335/475 ms budgets. Idle tree p50 mean was 29,021,014 bytes and median 28,877,664; idle app and tree matched. These do not prove language-ready startup or comparable workspace/server memory; no budget changed.
- OCaml/Haskell, structural parsing, Vim, Git, Markdown preview, preferences UI and debugger are planned scope, not implemented claims.

## Next steps and decisions

1. Resolve the reproduced first-Quit failure in #680 and #681 and verify the edited buffer, external disk contents, Save As and deliberate discard path when native startup is available.
2. Qualify the screen-based physical method before considering any change to the timestamp gate. Keep the Metal result visible and held.
3. Continue the stability queue one PR at a time: #666 pending-frame recovery, then #671 horizontal scroll, #672 unsaved overlays and #674 Finder/Dock opening. Refresh each remote head before final review.
4. Complete stability scenarios and give Deepak a build/test guide for five normal working days. Record acceptance explicitly.

No product-scope decision is pending. Separate approval remains necessary for
paid actions, dependencies, public APIs, unsafe boundaries and further gate
relaxation. Screen approval and milestone acceptance are requested when needed.

## Preservation and gotchas

- Owner worktree pending-frame-progress has seven modified files; never
  overwrite, stash, revert or delete them. Other existing worktrees stay intact.
- Every worktree owns its target/. Do not reuse build-script paths across
  worktrees. Native test filters can pass while running zero tests.
- Initial native visibility is sampled before the event loop; false there
  does not establish that a later physical failure was caused by occlusion.
- Ordinary benchmark CLI waits still need external bounds. The opt-in scene
  supervisor enforces one-minute quiet/five-minute maximum precondition wait.
- The prospective twelve-trial protocol does not rewrite historical results
  or change ordinary benchmark CLI defaults.
