# Deferred PR: unified diff overlay font synchronization

This is a fork-only handoff file, not part of the Eclipse contribution. **Delete `PR_PREPARATION.md` from the branch before opening the upstream PR.** Save this description locally first. No upstream PR is authorized during the freeze.

## Target

- Fork: `tobiasmelcher/eclipse.platform`
- Head: `d031119/unified-diff-overlay-font-sync`
- Upstream: `eclipse-platform/eclipse.platform`
- Base: `master`
- Independent baseline: `d44bad779bd1396a76ae252e3578aebdd089db67`, fetched 2026-11-26.
- Baseline development stream: `4.42.0-SNAPSHOT`.
- Separate footer contribution: `d031119/unified-diff-footer-performance`; this branch does not depend on it.

## PR title

Keep unified diff overlays synchronized with editor font changes

## PR description

<!-- PR_BODY_START -->
An open unified diff text overlay keeps its original font and size when the editor font changes, so zooming can leave its text and bounds out of sync with the editor. Synchronize the overlay font, line spacing, and bounds when the parent editor paints, without resetting unchanged properties or losing the text selection. Remove the listener when the overlay closes.
<!-- PR_BODY_END -->

## Evidence and scope for the next agent

The user manually confirmed that resizing the editor font updates the overlay correctly. Focused deterministic tests cover header and footer overlays, zooming in and out, mining movement, line spacing, preservation of text/styles/selection, and listener removal. The production change is confined to the overlay layout listener in `UnifiedDiffCodeMiningProvider`; its tests are in `UnifiedDiffCodeMiningProviderTest`. No footer cache or paint diagnostics belong to this branch.

The combined implementation passed 102 focused tests and a Pi/HAI Opus 4.8 high-effort showstoppers-only review (no showstoppers) before splitting. Each branch is validated independently during preparation; local run logs are `/tmp/split-overlay-*.log`. There is no new public API. Recheck bundle version requirements after rebasing onto the next development stream; do not blindly bump the frozen stream version now.

## Publication procedure after freeze

Independent split validation on 2026-11-26: Compare and the Team test bundle compile with existing warnings; `UnifiedDiffCodeMiningProviderTest` passes 29/29 and `UnifiedDiffManagerTest` passes 64/64, with zero failures/errors/skips. No full Tycho/API-baseline build is claimed.

The live upstream freeze workflow is https://github.com/eclipse-platform/eclipse.platform.releng.aggregator/blob/master/.github/workflows/verifyFreezePeriod.yml. At preparation time, its UTC RC windows start three days before RC1 (six before RC2) and end at midnight after the RC due date. The current RC2 window ends at **2026-11-28 00:00 UTC**, but `master` still uses the 4.42 stream; wait for the next major/minor stream to open as well. These dates are observations, not a permanent hard-coded release schedule.

1. Reread https://github.com/eclipse-platform/.github/pull/282 and https://github.com/eclipse-platform/eclipse.platform.ui/pull/4590#issuecomment-7155163954, plus the current contribution guidance. The former is a proposal, not yet a merged rule at preparation time; the latter also asks for restraint based on review capacity, not merely freeze dates.
2. Check live freeze milestones and verify that upstream `master` has opened a newer stream than `4.42.0-SNAPSHOT`. The RC window ending is not sufficient by itself. Reconfirm human review capacity and keep only a handful of active PRs.
3. Fetch `origin` and `melcher2`, and rebase this branch onto current `origin/master`. Review and resolve any shared-file conflicts without importing the unrelated footer change. Revalidate font/selection/listener behavior and run focused tests with the FastCycle skill. Review bundle versions/API checks.
4. Save the title/body locally, then `git rm PR_PREPARATION.md` and commit the removal with the private author email `tobiasmelch@gmail.com`. Keep `plan.md`, scripts, logs, and other handoff artifacts out of the upstream diff. Inspect `git diff origin/master...HEAD` and run `git diff --check`.
5. Push only to `melcher2`. If rebasing rewrites an already-pushed branch, use `--force-with-lease`, never an unconditional force push. Confirm that the remote branch is current, independently tested, and contains no handoff file.
6. Create one PR explicitly with base `master` and head `tobiasmelcher:d031119/unified-diff-overlay-font-sync`, using only the title and description above. Do not paste this entire handoff document into the PR.

The local queue at `/Users/D031119/git/eclipse-platform-pr-queue` retains the description after this file is removed. Run `python3 /Users/D031119/git/eclipse-platform-pr-queue/check_freeze.py` for a read-only status check. After the rebase, tests, handoff-file removal, and push, the guarded creation command is:

```sh
python3 /Users/D031119/git/eclipse-platform-pr-queue/check_freeze.py \
  --create-prs --branch d031119/unified-diff-overlay-font-sync \
  --confirm-tested --confirm-review-capacity
```

The script is not scheduled, never rebases or pushes, and refuses creation while frozen, before the next stream opens, for unexpected upstream diffs, or while this handoff file remains. If it rejects an updated upstream freeze workflow, review and update its policy pin instead of bypassing the gate.
