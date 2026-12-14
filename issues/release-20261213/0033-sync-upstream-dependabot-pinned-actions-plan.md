# Issue #33: chore: sync upstream commit e207e59 without Dependabot config

**Issue:** [#33](https://github.com/drmssst/Well-Architected-Reliability-Assessment/issues/33)
**Alias:** `0033-sync-upstream-dependabot-pinned-actions`

---

## Implementation plan — Issue #33: chore: sync upstream commit e207e59 without Dependabot config

### Phase A — Scope and approach

**Core change.** Bring upstream commit `e207e594024ae849e0032d482692fa6f7644fe97`
(`Azure/Well-Architected-Reliability-Assessment#199`) into the fork with a merge, by its
SHA and not the `upstream/main` tip. The merge delivers the Actions SHA pins in
`pestertests.yml` and `powershell.yml` and clears GitHub's "1 commit behind `Azure:main`"
message once the release ships. The Dependabot config the commit adds is removed in the
commit that follows the merge, so Dependabot never has a file to act on once the branch
is reviewed. The fork adds one `Patch` CHANGELOG entry.

**Two commits, so the decision can be revisited.** The owner's goal is that this topic
can be understood when it is revisited later. The work is two commits on the implement
branch:

1. `chore(#33): merge upstream commit e207e59`: a `git merge --no-ff` of the SHA, with
   the upstream content untouched. The commit keeps `e207e59` as its second parent, so
   the sync is recorded in history and the next upstream change stays conflict-free
   (investigation A2).
2. `chore(#33): remove Dependabot config brought in by e207e59`: deletes
   `.github/dependabot.yml` and adds the CHANGELOG entry. Its body states why the file
   was removed (the owner does not want Dependabot running on the fork).

The separation is deliberate, as in the investigation's B4 and D3. A throwaway-repo test
showed that when one merge commit also deletes the file, plain
`git log -- .github/dependabot.yml` returns nothing, so a later reader searching the
file's history finds no trace of it or of the decision. With the deletion in its own
commit, the same command lists both the upstream commit that added the file and the
commit that removed it, with the reason. The CHANGELOG entry shares the second commit
because it describes the same decision; no third commit is made. A later upstream edit
to `dependabot.yml` still produces a modify/delete conflict, resolved by deleting the
file again (investigation C6).

**Decisions carried from the investigation.**

- Merge, not cherry-pick; the merge happens on the implement branch, which then follows
  the normal release flow (B1, B2).
- Pins are kept; no repository setting is changed; no open upstream PR is taken (B3, B5).
- The workflow triggers, `FORK.md` and the module are not touched; CI on pull requests
  into release branches and the `FORK.md` corrections stay separate follow-ups the owner
  raises when ready (B6).

**Decisions made at planning, accepted by the owner.**

- The PR for this issue is merged with `gh pr merge <PR-N> --merge`, not the release
  skill's `--squash`, because a squash would drop `e207e59` from history (C1). The
  definition of done carries this step and the two ancestry checks.
- The work stops after both commits are made, so the owner can validate and edit on
  the issue branch before the PR is opened (B2).
- The owner runs the `workflow_dispatch` of `pestertests.yml` on the pushed branch before
  the PR is opened (C4).
- The owner confirms in repository settings that Dependabot version updates are off, and
  that no Dependabot PR is open. This is satisfied when the owner replies that it was
  checked (B3).

**Open decisions.** None remain for the owner before scope can be finalised.

**Sub-issues.** None are warranted: the change is one merge, one file deletion and one
CHANGELOG entry (investigation sizing estimate `XS`).

### Phase B — Document impact

**Docs scan.** Searching `docs/`, `README.md`, `FORK.md` and `.github/` for `dependabot`,
`e207e59` and the pinned-action references found nothing that describes the behaviour
this issue changes. Only the two workflow files carry the action references.
`FORK.md` has two statements the upstream commit makes stale (upstream "inactive since
June 2025", and the `.github` folder described as the fork's own tooling) plus a tag
table missing `v1.0.6-eoa.2`; they are deliberately left alone here and stay a separate
follow-up the owner raises when ready (investigation B6).

**In-flight docs scan.** The other planning and investigation docs under
`C:\wt\wara\docs\issues\` that mention `pestertests.yml` or `.github/workflows` are the
`#26` investigation and plan and the `#3` investigation. They refer to the workflow's
triggers, its Az module installs and its `continue-on-error` setting. This issue changes
none of those, only the `uses:` references, so no assumption in them is invalidated.

#### Affected documents

| File | Change needed |
| ---- | ------------- |
| `CHANGELOG.md` | Add one `Patch` entry under `[Unreleased]`, ending `(#33)`: upstream commit `e207e59` merged, `.github/dependabot.yml` removed, SHA pins kept, no change to any function exported by the WARA PowerShell module. Added in commit 2. |

#### Affected source files

| File | Change needed |
| ---- | ------------- |
| `.github/workflows/pestertests.yml` | Commit 1 (merge): `actions/checkout@v2` becomes `@0717577…` (`# v2.8.0`); a final newline is added. No hand edit. |
| `.github/workflows/powershell.yml` | Commit 1 (merge): `actions/checkout@v4` pinned to `@11d5960…` (`# v4.4.0`), `# v1.1` comment added to the `psscriptanalyzer-action` pin, `upload-sarif@v3` pinned to `@6f5948d…` (`# v3.37.9`). No hand edit. |
| `.github/dependabot.yml` | Added by commit 1 (merge) and deleted by commit 2. Absent from the net diff against the release branch. |

Not touched: `FORK.md`, `src/modules/**`, `config/**`, `package.json`, the workflow
triggers and repository settings.

#### Version impact

**Classification:** `patch`

| Term | Meaning |
| ---- | ------- |
| `major` | Breaking — existing consumers must update |
| `minor` | Additive, non-breaking new capability |
| `patch` | Invisible to consumers — bug fix, doc correction |

**Rationale:** only `.github/` CI files and `CHANGELOG.md` change; no exported function,
parameter, `.psd1` entry or `config/*.json` key is touched, so a module consumer sees no
difference. This matches how `#1` and `#4` were classified.

### Phase C — Testing requirements

**No new or modified tests.** No function, parameter, export or config key changes, and
the edits are to CI workflow files, which no Pester test under `src/tests/` exercises. No
test file is listed in Affected source files.

**Regression gate.** The existing full suite runs unchanged and must stay green:
`tools/Invoke-Pester.ps1 src/tests/`. The markdown linter runs on `CHANGELOG.md`.

**Verification checks.** These are commands and owner actions, not Pester tests. They
are carried into the definition of done.

| Check | When | Expected outcome |
| ----- | ---- | ---------------- |
| `git merge-tree --write-tree` of `e207e594024ae849e0032d482692fa6f7644fe97` against the release branch | Before commit 1 | Clean, no conflicts in the two workflow files (investigation C3). A conflict raises the estimate to `S` and goes to the owner before the merge. |
| `git log --oneline -- .github/dependabot.yml` on the implement branch | After commit 2 | Lists both `e207e59` (added) and the commit 2 deletion. This proves the decision is discoverable. |
| `git diff --stat <release-branch>...HEAD` | After commit 2 | Exactly `CHANGELOG.md`, `pestertests.yml` and `powershell.yml`; `dependabot.yml` absent. |
| `git merge-base --is-ancestor e207e59 origin/<release-branch>` | After the PR is merged into the release branch | Exit code 0, which proves the PR was merged with `--merge` and not `--squash` (investigation C1). |
| GitHub compare of the fork's `main` with `Azure:main` | After the release ships | 0 commits behind. |
| `workflow_dispatch` run of `pestertests.yml` on the pushed issue branch | Owner action, before the PR is opened | Run completes. It is the only way to exercise the pinned workflow before the release is PR'd into `main` (investigation C4). |
| Dependabot version updates off in repository settings, and no open Dependabot PR | Owner action | Owner replies that both were checked (investigation B3). |

### Phase D — Acceptance criteria

#### Acceptance criteria

- [x] **D1.** The implement branch contains a merge commit whose second parent is exactly
  `e207e594024ae849e0032d482692fa6f7644fe97`, so
  `git merge-base --is-ancestor e207e594024ae849e0032d482692fa6f7644fe97 HEAD` succeeds
  and no other upstream commit is brought in.
- [x] **D2.** The two commits are in this order, with these subjects:
  `chore(#33): merge upstream commit e207e59`, then
  `chore(#33): remove Dependabot config brought in by e207e59`. The second commit's body
  states that the owner does not want Dependabot running on the fork.
- [x] **D3.** `.github/dependabot.yml` does not exist at the branch tip, and
  `git log --oneline -- .github/dependabot.yml` lists both the upstream commit that added
  it and the deleting commit.
- [x] **D4.** `git diff e207e594024ae849e0032d482692fa6f7644fe97 HEAD -- .github/workflows`
  is empty, so the pins are exactly upstream's, and no workflow trigger changed.
- [x] **D5.** `git diff --stat <release-branch>...HEAD` lists exactly `CHANGELOG.md`,
  `.github/workflows/pestertests.yml` and `.github/workflows/powershell.yml`.
- [x] **D6.** `CHANGELOG.md` has one new `Patch` entry under `[Unreleased]` ending
  `(#33)`. It states that upstream commit `e207e59` was merged, that
  `.github/dependabot.yml` was removed, that the SHA pins were kept and that no function
  exported by the WARA PowerShell module changed.
- [ ] **D7.** After the PR is merged into the release branch,
  `git merge-base --is-ancestor e207e59 origin/<release-branch>` exits 0, and after the
  release ships, GitHub's compare of the fork's `main` with `Azure:main` shows 0 commits
  behind.
- [x] **D8.** The owner has confirmed that Dependabot version updates are off in
  repository settings and that no Dependabot PR is open on the fork.

#### D9. Sizing estimate

**Estimate:** XS

| Driver | Weight | Reasoning |
| ------ | ------ | --------- |
| Merge `e207e59` by SHA | Low | One commit, three files, 21 lines; clean against `main` today and the two workflow files are untouched on the fork. Workflow files change only through the merge. |
| Delete `.github/dependabot.yml` | Low | One file, nothing refers to it; done in commit 2. |
| CHANGELOG entry | Low | One entry following the precedent of `#1` and `#4`; done in commit 2. |
| Verification steps | Medium | Full Pester suite, the dry-run merge, the file-history and net-diff checks, the ancestry check, the compare against `Azure:main`, a workflow dispatch and the owner's Dependabot-off check. |
| Non-standard merge into the release branch | Medium | `gh pr merge --merge` replaces the release skill's `--squash` for this one PR (investigation C1). |

**Per-commit breakdown:** commit 1 is the merge and its dry run (XS); commit 2 is the
deletion plus the CHANGELOG entry and lint (XS).

**Primary uncertainty drivers:**

- The release branch may carry changes to the two workflow files that conflict with the
  merge (investigation C3).
- Upstream may merge more commits before implementation; merging by SHA contains this
  (investigation C2).
- The owner's validation and edits on the issue branch (investigation B2) are open-ended
  and are not counted in this estimate.
- A squash merge by mistake would force a redo of the ancestry (investigation C1).

Upgrade to `S` if the dry run against the release branch shows a conflict, or if the
owner decides to edit the workflow files or the pins during validation.

### Phase E — Definition of done

#### Definition of done

Standard items:

- [ ] All acceptance criteria verified
- [x] All affected documents updated
- [ ] All tests in Testing Requirements written and passing (none are new; the
  verification checks in Phase C are run instead)
- [x] Full PowerShell suite (`tools/Invoke-Pester.ps1 src/tests/`) green
- [x] Manual smoke test passed (verify behavior against testbed artifacts, where
  applicable). No module behavior changes, so the manual checks are the owner's items
  below.
- [x] CHANGELOG entry added with correct classification
- [x] All modified Markdown files pass lint
- [ ] PR opened targeting the release branch

Issue-specific items:

- [x] Dry-run `git merge-tree --write-tree` of
  `e207e594024ae849e0032d482692fa6f7644fe97` against the release branch was clean before
  commit 1
- [x] Work stopped after both commits so the owner could validate and edit on the issue
  branch before the PR was opened (owner replies)
- [ ] Owner ran the `workflow_dispatch` of `pestertests.yml` on the pushed issue branch
  and it completed (owner replies). **Skipped:** the fork has no GitHub Actions compute,
  so the pinned workflows are first exercised when the release is PR'd into `main`.
- [x] Owner confirmed Dependabot version updates are off in repository settings and that
  no Dependabot PR is open (owner replies)
- [ ] The PR body tells the owner to merge with `gh pr merge <PR-N> --merge`, not the
  release skill's `--squash`
- [ ] After the PR was merged into the release branch,
  `git merge-base --is-ancestor e207e59 origin/<release-branch>` exits 0
- [ ] After the release shipped, GitHub's compare of the fork's `main` with `Azure:main`
  shows 0 commits behind

## Reflection

**Estimate:** `XS`

**Actual:** About right: the merge was clean and the deletion and CHANGELOG entry were
trivial.

**Drivers that materialised:**

- Merge `e207e59` by SHA: the dry run was clean and the release branch equalled `main`,
  so there was no conflict.
- Verification steps: the most effort; the `workflow_dispatch` check could not be run
  because the fork has no GitHub Actions compute, and was skipped.
- Non-standard merge into the release branch: not yet exercised; it falls at the PR
  step.

**Surprises (not in sizing estimate):**

- The fork has no GitHub Actions compute, so the pinned workflows are first exercised
  when the release is PR'd into `main`.
- Acceptance criteria D2, D3 and D5 could only be verified after commit 2, so
  verification ran in two passes.

**Revised size verdict:** Same size, `XS`.
