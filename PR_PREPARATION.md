# Deferred PR: unified diff footer scrolling performance

This is a fork-only handoff file, not part of the Eclipse contribution. **Delete `PR_PREPARATION.md` from the branch before opening the upstream PR.** Save this description locally first. No upstream PR is authorized during the freeze.

## Target

- Fork: `tobiasmelcher/eclipse.platform`
- Head: `d031119/unified-diff-footer-performance`
- Upstream: `eclipse-platform/eclipse.platform`
- Base: `master`
- Independent baseline: `d44bad779bd1396a76ae252e3578aebdd089db67`, fetched 2026-11-26.
- Baseline development stream: `4.42.0-SNAPSHOT`.
- Separate overlay contribution: `d031119/unified-diff-overlay-font-sync`; this branch does not depend on it.

## PR title

Improve unified diff footer scrolling performance

## PR description

<!-- PR_BODY_START -->
Large syntax-colored unified diff footers repeat text layout and detailed-highlight calculations on every repaint, making scrolling sluggish. Cache the footer rendering and replay visible content, rebuilding when fonts, whitespace settings, or text presentation change while preserving clipping and resource disposal.

In a manual ABAP test with an 8,063-character footer, the user reported noticeably smoother scrolling. Average cached paint time fell from 145.1 ms to 14.6 ms, and the overall average including rebuilds fell from 145.1 ms to 24.3 ms. These are observed manual results from different runs, not timing guarantees; initial rendering remains expensive.
<!-- PR_BODY_END -->

## Manual evidence for the next agent

| Manual measurement | Before | After |
| --- | ---: | ---: |
| Average regular footer paint / cached replay | 145.112 ms | 14.588 ms |
| Overall average, including rebuilds | 145.112 ms | 24.315 ms |
| Maximum regular footer paint / cached replay | 179.103 ms | 28.165 ms |
| Total footer paints | 70 | 82 |
| Cached paints | Not available | 76 |
| Styled-text / detailed-background calculations | 70 each | 6 each |

The after-run reused the cache on 92.7% of paints. Cached painting was approximately 10× faster; the overall observed per-paint average was approximately 6× faster. Rebuilds averaged 141.621 ms, and the first complete footer paint took 191.596 ms. Four additional rebuilds appeared late in the run, with no recorded reason; do not claim that their cause is known. Cached paint peaks can still exceed a 60 Hz frame budget. Timings are inclusive/nested: do not add parent and child times or compare differently sized run totals as a controlled benchmark.

These measurements were collected on the combined implementation before final guard refinements and diagnostic cleanup, not freshly on this split branch. The overlay layout change does not implement the footer cache, but the split itself has no new manual measurement. Temporary measurement/console code has been removed. Historical synthetic measurements are retained in the original local `plan.md`, not in the upstream contribution.

## Scope and correctness evidence

The change caches relative highlight geometry and ordered text/whitespace commands, skips invisible content, invalidates relevant rendering settings/presentation, and validates cached font/color resources. Plain rendering stays uncached. Clipping and GC state are preserved, and disposal/reentrant-presentation guards prevent republishing invalid caches. Deterministic tests cover cache reuse, clips/movement, layout changes, alpha, disposed resources, fallback, disposal, and a large footer. The overlay layout listener is not part of this branch.

The combined implementation passed 102 focused tests and a Pi/HAI Opus 4.8 high-effort showstoppers-only review (no showstoppers) before splitting. Each branch is validated independently during preparation; local run logs are `/tmp/split-footer-*.log`. There is no new public API. Recheck bundle version requirements after rebasing onto the next development stream; do not blindly bump the frozen stream version now.

## Publication procedure after freeze

Independent split validation on 2026-11-26: Compare and the Team test bundle compile with existing warnings; `UnifiedDiffCodeMiningProviderTest` passes 36/36 and `UnifiedDiffManagerTest` passes 64/64, with zero failures/errors/skips. No full Tycho/API-baseline build is claimed.

The live upstream freeze workflow is https://github.com/eclipse-platform/eclipse.platform.releng.aggregator/blob/master/.github/workflows/verifyFreezePeriod.yml. At preparation time, its UTC RC windows start three days before RC1 (six before RC2) and end at midnight after the RC due date. The current RC2 window ends at **2026-11-28 00:00 UTC**, but `master` still uses the 4.42 stream; wait for the next major/minor stream to open as well. These dates are observations, not a permanent hard-coded release schedule.

1. Reread https://github.com/eclipse-platform/.github/pull/282 and https://github.com/eclipse-platform/eclipse.platform.ui/pull/4590#issuecomment-7155163954, plus current contribution guidance. Respect review capacity as well as release timing; the proposed numeric cap is not yet a merged rule at preparation time.
2. Check live freeze milestones and verify that upstream `master` has opened a newer stream than `4.42.0-SNAPSHOT`. Reconfirm human review capacity and keep only a handful of active PRs; wait for earlier contributions when appropriate.
3. Fetch `origin` and `melcher2`, and rebase this independent branch onto current `origin/master`. The two contributions edit the same source/test files, so a later rebase may need conflict resolution after one merges. Keep only this footer fix in the upstream diff. Review bundle versions/API checks, run focused FastCycle tests, and manually recheck scrolling/whitespace/fonts as needed.
4. Save the title/body locally, then `git rm PR_PREPARATION.md` and commit the removal with the private author email `tobiasmelch@gmail.com`. Keep `plan.md`, scripts, logs, and other handoff artifacts out of the upstream diff. Inspect `git diff origin/master...HEAD` and run `git diff --check`.
5. Push only to `melcher2`; use `--force-with-lease` only if a rebase requires it. Confirm that the remote branch is current, independently tested, and contains no handoff file.
6. Create one PR explicitly with base `master` and head `tobiasmelcher:d031119/unified-diff-footer-performance`, using only the title and description above. Do not paste this entire handoff document into the PR.

The local queue at `/Users/D031119/git/eclipse-platform-pr-queue` retains the description after this file is removed. Run `python3 /Users/D031119/git/eclipse-platform-pr-queue/check_freeze.py` for a read-only status check. After the rebase, tests, handoff-file removal, and push, the guarded creation command is:

```sh
python3 /Users/D031119/git/eclipse-platform-pr-queue/check_freeze.py \
  --create-prs --branch d031119/unified-diff-footer-performance \
  --confirm-tested --confirm-review-capacity
```

The script is not scheduled, never rebases or pushes, and refuses creation while frozen, before the next stream opens, for unexpected upstream diffs, or while this handoff file remains. If it rejects an updated upstream freeze workflow, review and update its policy pin instead of bypassing the gate.
