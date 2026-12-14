# Investigation: #33 — chore: sync upstream commit e207e59 without Dependabot config

**Issue:** [#33](https://github.com/drmssst/Well-Architected-Reliability-Assessment/issues/33)
**Alias:** `0033-sync-upstream-dependabot-pinned-actions`
**Branch:** `investigate/issue-33-sync-upstream-dependabot-pinned-actions`
**Milestone:** `Backlog`

## Phase A — Findings

### Problem and desired outcome

Upstream `main` is one commit ahead of the fork: `e207e59`, upstream PR `#199`. It adds
`.github/dependabot.yml` and pins the Actions in the two workflow files to commit SHAs.
The fork has not touched those files, so the commit applies cleanly. What is unknown is
how to bring it in so that later upstream syncs stay cheap, and where the Dependabot
pull requests it enables should land, given that this fork works on dated release
branches and not on `main`.

The desired outcome is that the fork carries the upstream change by a route that keeps
future syncs conflict-free, that the fork's own branch model decides where Dependabot
pull requests go, and that it is clear what else must happen before Dependabot opens
anything at all. The remainder of Phase A establishes what is true today against that
outcome so that the gap is clear and Phase B decisions are grounded.

Prior art read first: the issue body and its one comment, the `## Fast-track scan`
comment (result `NOT FLAGGED`; rows 1 and 3 failed). No earlier investigation or
compact plan exists for this issue.

---

### A1. What the commit changes, and what the fork has in those files

`git fetch upstream` shows `HEAD..upstream/main` is exactly one commit, `e207e59`
(2026-11-25), three files, 16 insertions and 5 deletions. The fork's `.github/workflows`
is byte-identical to the shared base `8683227`: `git diff 8683227 HEAD --
.github/workflows` is empty.

| File | Change in `e207e59` |
| --- | --- |
| `.github/dependabot.yml` | New. One `github-actions` ecosystem at `/`, weekly, one group matching `*`, `cooldown.default-days: 7`. No `target-branch`, no `labels`, no `commit-message` block, no other ecosystem. |
| [pestertests.yml](/C:/wt/wara/investigate/issue-33/.github/workflows/pestertests.yml) | `actions/checkout@v2` becomes `@0717577…` (`# v2.8.0`); a missing final newline is added. |
| [powershell.yml](/C:/wt/wara/investigate/issue-33/.github/workflows/powershell.yml) | `actions/checkout@v4` becomes `@11d5960…` (`# v4.4.0`); `psscriptanalyzer-action` gains a `# v1.1` comment on its existing pin; `codeql-action/upload-sarif@v3` becomes `@6f5948d…` (`# v3.37.9`). |

The pins resolve as their comments claim. The `actions/checkout` SHAs are the commits
behind tags `v2.8.0` and `v4.4.0`, the `psscriptanalyzer-action` SHA is the commit behind
`v1.1`, and the `codeql-action` SHA is what the annotated tag `v3.37.9` dereferences to.

**Gap against desired outcome.** None in content: the change is small and verified. The
gap is entirely in how it is brought in and what surrounds it (A2 to A5).

### A2. History shape: a merge and a cherry-pick differ for the next sync

The fork's `main` contains upstream history. `git merge-base HEAD upstream/main` is
`8683227`, the commit tagged `v1.0.6-eoa.0`, and it is also the direct parent of
`e207e59`. [FORK.md](/C:/wt/wara/investigate/issue-33/FORK.md) describes later upstream
adoption as a rebase onto a new upstream release, which gives
`<new upstream version>-eoa.1`; the module is unchanged by `e207e59` (it is not a
release and touches no file under `src/modules/wara`).

A live upstream PR shows the practical difference. Dependabot PR `#200` is based on
`e207e59` and bumps the very lines `#199` pinned. I built both candidate histories with
plumbing commands (no ref or working-tree change) and merged the `#200` branch into each:

| Route simulated | Parents of the sync commit | Result of then merging upstream PR `#200` |
| --- | --- | --- |
| Cherry-pick of `e207e59` | `HEAD` only | Conflict in `pestertests.yml` and `powershell.yml` |
| Merge of `upstream/main` | `HEAD` and `e207e59` | Clean |

With a cherry-pick the merge base for the next sync is still `8683227`, so git sees the
fork's pinned line and upstream's newer pin as two different edits of the base line. A
merge moves the base to `e207e59`, where only upstream has changed it again.

**Gap against desired outcome.** The issue asks whether to merge or cherry-pick; the
evidence is that only the merge keeps the next upstream workflow change conflict-free.
The merge also records the sync in history, which the issue named as a reason to prefer
it. What the merge route costs the fork's release flow is not yet examined (A4).

### A3. Open upstream pull requests

Five upstream PRs are open and all touch the same files.

| PR | Author | Base state | Touches | Mergeable upstream |
| --- | --- | --- | --- | --- |
| `#195` | `danfiedler-msft` | Pre-`#199` | `dependabot.yml` (identical content to `#199`), both workflows (same pins, plus it removes the `with: ref: ${{ github.head_ref }}` lines in `pestertests.yml`) | Conflicting |
| `#196`, `#197`, `#198` | `copilot-swe-agent` | Pre-`#199` | `pestertests.yml` only: remove the `with:` block holding `ref: ${{ github.head_ref }}` (`#198`'s diff read in full; `#196` and `#197` show the same two removed lines) | Conflicting |
| `#200` | `dependabot` | On `e207e59` | Both workflows: `actions/checkout` to `v7.0.1` in both, `upload-sarif` to `v4.39.3` | Mergeable |

`#195` duplicates `#199`'s `dependabot.yml` and pins, so it appears superseded. `#196`
to `#198` are three attempts at one change to the Pester checkout. They conflict
upstream already, independently of anything the fork does. `#200` is Dependabot's first
pull request from the config this issue would bring in, which shows the config produces
real updates.

If any of these merge upstream later, a fork that took `e207e59` by merge receives them
as ordinary changes. A conflict would arise only if the fork itself edits the same lines.

**Gap against desired outcome.** None of the open PRs is a prerequisite for taking
`e207e59`. Whether the fork should take `#200`'s bumps, and when, is a separate
decision from this sync; none of the five is in the commit.

### A4. The fork's branch model and where Dependabot pull requests would land

Facts established about the fork:

- Default branch is `main`. It has no branch protection and the repository has no
  rulesets. Only `main`, `docs/main` and three inherited upstream branches exist; no
  `release/*` branch exists on `origin` today.
- Issue work targets `release/YYYYMMDD`: `implement-issue` Step 9b opens its PR against
  `<release-branch>`. `ship-release` then brings the release into `main`, by
  fast-forward when `main` has nothing the release lacks (`ahead`) and by a PR when the
  histories have `diverged`, tags `main`, and deletes the release branch (Steps 2, 3, 7).
- Both workflows trigger only for `main`: `pestertests.yml` on `pull_request` to
  `main` and `workflow_dispatch`; `powershell.yml` on `push` to `main`, `pull_request`
  to `main` and a weekly cron. A pull request into a release branch triggers neither
  workflow.
- Dependabot opens version-update pull requests against the default branch unless the
  update entry sets `target-branch`. That key is a fixed string in `dependabot.yml`;
  the release branches are dated, short-lived and deleted at ship time, so no fixed
  value would track them.
- A Dependabot pull request has no issue behind it, whereas the fork's lifecycle and
  [COMMIT_GUIDELINES.md](/C:/wt/wara/investigate/issue-33/.github/COMMIT_GUIDELINES.md)
  tie every commit to `(#N)`.

**Gap against desired outcome.** Left at its default, Dependabot would merge into `main`
outside the release flow, and any such merge makes `main` ahead of the next release
branch, which sends `ship-release` down its `diverged` path. Pointing Dependabot at a
release branch is not possible with a static key. How the fork wants these pull requests
to travel is a decision the issue explicitly leaves open.

### A5. Dependabot will not run on the fork until it is switched on

GitHub documents that version updates are not enabled automatically on a fork when a
`dependabot.yml` is present, so that a fork owner does not turn them on by pulling the
file in. The fork's current settings are consistent with that: `security_and_analysis`
reports `dependabot_security_updates: disabled`, and the `vulnerability-alerts` endpoint
returns 404. This is the repository's settings, not a file in the repo, so it cannot be
delivered by the sync commit. I did not check the Dependabot tab in the UI, so whether
version updates are already switched on is not established; the API output above only
shows that security updates are off.

Two further facts bear on what the file would cover. `dependabot.yml` lists only the
`github-actions` ecosystem, while the fork carries a root `package.json` used by its
markdownlint tooling, which the file does not cover. And the repository setting
`sha_pinning_required` is `false`, so nothing enforces the pins the commit adds.

**Gap against desired outcome.** Even after the sync lands, the fork's workflows remain
unmonitored until someone enables the feature in repository settings. That step is
manual and outside any commit.

### A6. Fork documents that the sync touches or contradicts

- [FORK.md](/C:/wt/wara/investigate/issue-33/FORK.md) states the `.github` folder is the
  fork's own issue-lifecycle tooling, and states that upstream "has been inactive since
  June 2025". `e207e59` is dated 2026-11-25 and lives in `.github`, and upstream now has
  a live Dependabot PR (`#200`), so both statements no longer describe the repository
  once the commit lands. FORK.md has no record of upstream syncs.
- FORK.md's tag table lists `v1.0.6-eoa.0` and `v1.0.6-eoa.1`; the fork also has a tag
  `v1.0.6-eoa.2`. That is a pre-existing inconsistency outside this issue.
- [CHANGELOG.md](/C:/wt/wara/investigate/issue-33/CHANGELOG.md) has one entry per issue
  under `Unreleased`, grouped `Minor` and `Patch`, each ending in `(#N)` and stating
  whether any exported module function changed.
- [PULL_REQUEST_TEMPLATE.md](/C:/wt/wara/investigate/issue-33/.github/PULL_REQUEST_TEMPLATE.md)
  is upstream's template, with a "Breaking Changes" section and checkboxes aimed at
  upstream contribution.

**Gap against desired outcome.** The sync needs a CHANGELOG entry in the fork's usual
form and probably a FORK.md note; whether the stale FORK.md statements are in scope is
open.

### A7. Open questions for Phase B

1. Should the sync be a merge of `upstream/main`, or a cherry-pick of `e207e59`? A2
   shows the merge keeps the `#200` update conflict-free; does anything outweigh that,
   such as a preference for a linear history on `main`?
2. If merged, where does the merge happen: on this issue's implement branch, merging
   `upstream/main` into it before the PR to the release branch, so the merge commit
   travels through the normal release flow?
3. Where should Dependabot pull requests target: `main` (the default, outside the
   release flow), or should the fork accept that they need a manual retarget, or
   change what Dependabot does, for example by lowering its frequency or limiting
   which PRs are opened?
4. Should the file be taken exactly as upstream wrote it, to keep later merges clean,
   or adapted for the fork (a `commit-message` prefix matching Conventional Commits,
   `labels`, a second ecosystem for `package.json`)? Adapting a file the fork merged
   from upstream creates a divergence that future merges must resolve.
5. Does enabling Dependabot version updates in repository settings belong inside this
   issue's definition of done, given it cannot be committed, and how should it be
   verified?
6. Should the fork pick up any open upstream PR with the sync, in particular `#200`,
   or leave all five for a later sync? Is any of them relevant to the fork at all?
7. Is the lack of CI on pull requests into release branches (A4) in scope, a separate
   issue, or only to be noted?
8. What does the sync need in documentation: the CHANGELOG entry, and are the stale
   FORK.md statements (A6) in scope or a separate chore?

---

## Phase B — Approach decisions

The owner's inputs that shaped these decisions: nothing from upstream may reach `main`
without the owner validating and editing it on an issue branch first; the owner does not
want Dependabot running on the fork; and the owner wants GitHub's "1 commit behind
`Azure:main`" message on the fork to go away. At the time of Phase A, GitHub's compare
reported the fork as 16 commits ahead of and 1 commit behind `Azure:main`, and that one
commit is `e207e59`.

The issue title was changed from "chore: sync upstream commit e207e59 (Dependabot config
and pinned Actions)" to "chore: sync upstream commit e207e59 without Dependabot config",
at the owner's request, to match the decisions below.

### B1. Merge `upstream/main`; do not cherry-pick (resolves A7 Q1)

**Decision:** bring the commit in with a merge of `upstream/main`.

**Rationale:** it is the only route that satisfies both the owner's outcome and A2. The
"behind" message counts commits upstream has that the fork's history lacks, and a
cherry-pick leaves `e207e59` itself absent, so the message would stay. A merge also keeps
the next upstream workflow change, such as `#200`, conflict-free (A2 simulation).

**Rejected:**

- Cherry-pick: leaves the "1 commit behind" message and conflicts on the next upstream
  edit to the pinned lines.
- `git merge -s ours` (records the merge, takes no content): clears the message but
  discards the SHA pins, and every later upstream change to those lines would need a
  manual resolution.

### B2. Merge on the issue branch, validate there, then follow the release flow (resolves A7 Q2)

**Decision:** the merge happens on this issue's implement branch. The owner validates
and edits there, opens a PR into the release branch, and chooses when to PR the release
into `main`. Nothing is merged onto the release branch or `main` directly.

**Rationale:** this is the fork's normal flow and matches the owner's stated need to
review upstream content before it travels. The "behind" message clears on GitHub only
once the merge reaches the fork's `main`, so the message remains until the release ships.

**Rejected:** merging upstream into the release branch or `main` directly, which skips
the validation step the owner wants.

### B3. Remove `dependabot.yml`; Dependabot PR targeting no longer applies (resolves A7 Q3 and Q5)

**Decision:** the merge brings `.github/dependabot.yml` in, and a follow-up commit on
the same branch deletes it. The SHA pins in the two workflow files stay. Nothing is
done to repository settings, and Dependabot opens no pull requests on the fork.

**Rationale:** the owner does not want Dependabot running, and without the file nothing
can start it by accident. On a fork, GitHub does not enable version updates just because
the file is present (A5), so the deletion is the second safeguard. Keeping the pins keeps
the supply-chain benefit the commit gives, and the owner can update the pins by hand.

**Verification, rather than enabling:** the plan should confirm Dependabot is off, since
A5 did not check the Settings page. That check is for the owner to run in the repository
settings, in line with the manual-test convention that it is satisfied once the owner
replies. The plan should also confirm that the fork has no open Dependabot PR.

**Rejected:**

- Keeping the file with the default target (`main`): Dependabot PRs would bypass the
  issue, release and `main` review path the owner uses.
- Keeping the file and retargeting each PR to a release branch by hand: those PRs would
  get no CI (A4) and each one is manual work.
- Keeping the file but never enabling it in settings: it leaves a dormant trigger in the
  repository.
- Reverting the pins as well as deleting the file: it loses the pinning protection and
  makes later upstream changes to those lines conflict.

### B4. Take the upstream files as written, then delete in a separate commit (resolves A7 Q4)

**Decision:** the merge commit carries the upstream content untouched. The deletion of
`dependabot.yml` is a separate commit with its own message. No other edit is made to the
workflow files.

**Rationale:** history then shows the sync and the owner's superseding decision as two
steps, and the merge stays clean for any later upstream change to the workflow files.
Folding the deletion into the merge commit would hide the decision.

**Consequence for later syncs:** if upstream later edits `dependabot.yml`, the merge will
report a modify/delete conflict, and the resolution is to delete the file again.

**Rejected:** adapting the file (a commit-message prefix, an npm ecosystem), which is
moot once the file is removed.

### B5. Leave all five open upstream PRs for a later sync (resolves A7 Q6)

**Decision:** no open upstream PR is taken with this sync.

**Rationale:** none is part of `e207e59` and none is a prerequisite (A3). `#195` is
superseded by `#199`. `#200` is a Dependabot bump the owner does not want in the
automated form. `#196` to `#198` change the Pester checkout and are still conflicting
upstream. If any merges upstream later, the owner sees the "behind" message again and
takes it through the same flow. If `#200` merges, its changes to the workflow lines apply
cleanly after this sync (A2), and its pins are the owner's decision to accept.

**Rejected:** taking `#200` now, which would add bumps the owner has not reviewed.

### B6. Documentation: CHANGELOG entry only; two separate follow-ups (resolves A7 Q7 and Q8)

**Decision:** this issue adds one CHANGELOG entry and nothing else in documentation. It
goes under `Unreleased` in the `Patch` group, in the form of the existing entries: the
upstream commit merged, `dependabot.yml` removed, SHA pins kept, no change to any
exported module function, ending in `(#33)`. FORK.md is not edited here.

Two items are raised as separate issues, outside this issue's definition of done. They
are not created by this investigation; the owner raises them when ready.

- **CI on pull requests into release branches (A4):** a change to the workflows' branch
  filters, which would make the merged workflow files differ from upstream.
- **FORK.md corrections (A6):** the "inactive since June 2025" statement and the tag
  table that lacks `v1.0.6-eoa.2`.

**Rationale:** both are about how the fork is set up, not the upstream sync, and putting
them here would mix unrelated changes into a merge the owner wants to validate.

**Rejected:** correcting FORK.md in this issue, or editing the workflow triggers here.

---

## Phase C — Risks and prerequisites

### C1. The release flow squash-merges issue PRs, which would undo the merge (High)

**Mechanism.** `approve-ready-for-release` Step 4 merges every issue PR with
`gh pr merge <PR-N> --squash` (line 155 of its SKILL.md). A squash merge writes one
single-parent commit holding the net diff, so `e207e59` never becomes an ancestor of the
release branch or of `main`. The fork's repository settings allow merge, squash and
rebase merges, so nothing stops it. A rebase merge also flattens a merge commit. The
result would defeat B1: GitHub would keep saying "1 commit behind", and the merge base
for the next sync would stay at `8683227`, which brings back the `#200` conflict shown
in A2. `ship-release` is not affected: it fast-forwards `main` when it can and uses
`gh pr merge --merge` when the branches have diverged.

**Mitigation.** The one PR for this issue must be merged with a merge commit, by hand:
`gh pr merge <PR-N> --merge`, in place of the skill's Step 4 command. Two checks catch
a mistake: after the merge into the release branch,
`git merge-base --is-ancestor e207e59 origin/<release-branch>` must succeed; after
shipping, GitHub's compare of the fork's `main` with `Azure:main` must show 0 commits
behind. Changing the skill to choose the merge method per issue is a separate change and
is not part of this issue.

### C2. Merging the branch tip would bring in more than `e207e59` (Medium)

**Mechanism.** `upstream/main` is one commit ahead today, but upstream has open PRs and
a live Dependabot PR (A3). If one merges before this issue is implemented, merging
`upstream/main` would pull in that commit too, under an issue titled for `e207e59` and
before the owner has reviewed it.

**Mitigation.** Merge the commit by its SHA, `e207e594024ae849e0032d482692fa6f7644fe97`,
and not the branch tip. Any later upstream commit then stays a separate, later sync. The
message on GitHub shows how many commits remain behind; it clears only when every
upstream commit is merged, so it will show again whenever upstream moves.

### C3. The clean-merge result was checked against `main`, not the release branch (Low)

**Mechanism.** The dry run in A1 and A2 used the fork's `main` at the time. The release
branch will have other issues' changes, and any that touch the two workflow files would
conflict with the merge.

**Mitigation.** Repeat `git merge-tree --write-tree` against the release branch at the
start of implementation. The fork's workflow files have not changed since `8683227`, and
nothing in the current backlog is known to edit them.

### C4. The pinned workflows will not run before they reach `main` (Low)

**Mechanism.** Pull requests into a release branch trigger no workflow (A4), so the edited
workflow files are first exercised when the release is PR'd into `main`. A broken pin
would then show at the last step.

**Mitigation and evidence.** The pins change very little in practice:

| Pin | Floating tag today | Does the pin change what runs? |
| --- | --- | --- |
| `actions/checkout@v2` to `0717577…` | `v2` points at `0717577…` | No: the same commit |
| `actions/checkout@v4` to `11d5960…` | `v4` points at `11d5960…` | No: the same commit |
| `psscriptanalyzer-action@6b2948b…` | Already a SHA | No: only a comment is added |
| `codeql-action/upload-sarif@v3` to `6f5948d…` (`v3.37.9`) | `v3` points at a newer commit, `bd1677e…` | Yes: it runs `v3.37.9`, one or more patch releases behind |

Upstream's own runs on `e207e59` also finished successfully for `PSScriptAnalyzer` and
the SARIF upload. The Pester workflow has `workflow_dispatch`, so the owner can run it on
the issue branch before the PR if wanted. The `upload-sarif` step is the only changed
behaviour; it is a minor, low-impact difference.

### C5. The pins go stale and nothing updates them (Low, accepted)

**Mechanism.** B3 removes the only automation that would refresh them. The checkout pin
for `pestertests.yml` is `v2.8.0`, an action that declares `using: node12` in its
`action.yml`. That was already true before this sync, because `v2` resolves to the same
commit (C4), so the sync does not introduce it.

**Mitigation.** None inside this issue. The owner updates pins by hand when wanted. The
age of the Pester checkout pin is a candidate topic for the separate CI issue (B6).

### C6. Later upstream edits to `dependabot.yml` will conflict (Low, accepted)

**Mechanism.** Once the fork deletes the file (B3), a later upstream commit that edits it
produces a modify/delete conflict at merge time.

**Mitigation.** Resolve by deleting the file again, as recorded in B4. This is a few
seconds of work per occurrence.

### C7. The default merge message does not follow the commit guidelines (Low)

**Mechanism.** `git merge` writes `Merge commit 'e207e59…'`, while
[COMMIT_GUIDELINES.md](/C:/wt/wara/investigate/issue-33/.github/COMMIT_GUIDELINES.md)
asks for `<type>(#<issue>): <title>`.

**Mitigation.** Give the merge an explicit message such as
`chore(#33): merge upstream commit e207e59`.

### C8. Dependabot starting on the fork despite the removal (False alarm)

Dependabot version updates are enabled by committing a `dependabot.yml`, and on a fork
GitHub does not enable them just because the file arrives (A5). With the file deleted
there is nothing for a settings switch to act on. The fork has no Dependabot branch and
no open Dependabot PR. The remaining step is B3's check that the owner confirms in
settings, which closes the one thing A5 could not establish from the API.

### C9. The upstream commit hiding something malicious (False alarm for this commit)

The commit changes three files and 21 lines (A1). Every pinned SHA matches the commit
that the named tag in the real action repository points at: the two `actions/checkout`
tags, `psscriptanalyzer-action` `v1.1` and the annotated `codeql-action` tag `v3.37.9`.
The owner also reviews the diff on the issue branch before any PR (B2). The risk the
owner raised, about Dependabot, is removed by B3, not by trust in the commit.

### C10. Prerequisites

- **No blocking issue.** Neither follow-up issue in B6 has to land first.
- **A release branch is needed.** None exists on `origin` today, and this issue sits in
  the `Backlog` milestone. It needs a release milestone and a `release/YYYYMMDD` branch
  before implementation, which the normal lifecycle provides.
- **C1's manual merge** is a prerequisite for the merge step, not for planning.

---

## Phase D — Ready-to-plan summary

### D1. Files in scope

The net change from the release branch to the issue branch is three files. The merge
brings `dependabot.yml` in and the next commit removes it, so it is not in the net diff.

| File | Change | Source |
| --- | --- | --- |
| `.github/workflows/pestertests.yml` | `actions/checkout@v2` becomes `@0717577…` (`# v2.8.0`); final newline added | Merge of `e207e59` |
| `.github/workflows/powershell.yml` | `actions/checkout@v4`, `psscriptanalyzer-action` and `upload-sarif@v3` pinned or annotated | Merge of `e207e59` |
| `CHANGELOG.md` | One `Patch` entry under `Unreleased`, ending `(#33)` | Written by hand (B6) |
| `.github/dependabot.yml` | Added by the merge, deleted by the next commit; absent from the net diff | B3, B4 |

Not touched: `FORK.md`, `src/modules/**`, `config/**`, `package.json`, and the workflow
triggers.

### D2. Decisions deferred to planning

1. **Carrying the C1 merge-method override.** Options: (a) a line in the plan's
   definition of done and in the PR body telling the owner to run
   `gh pr merge <PR-N> --merge`; (b) (a) plus the two ancestry checks from C1 as
   definition-of-done items; (c) change `approve-ready-for-release` so the merge method
   is chosen per issue. Recommend (b); (c) is a separate issue.
2. **Pause after the merge for the owner's validation.** B2 says the owner validates
   and edits on the issue branch. Options: the plan stops after the merge and deletion
   commits until the owner replies, or it stops only before the PR. Recommend stopping
   after the merge commit, so edits land before the PR is opened.
3. **Running the Pester workflow on the branch (C4).** Options: include a
   `workflow_dispatch` run of `pestertests.yml` on the pushed issue branch as a
   definition-of-done item, or leave it to the release-to-`main` PR. Recommend
   including it; it costs one click.
4. **Where the Dependabot-off check sits (B3).** The owner confirms in repository
   settings that version updates are off. Options: a definition-of-done item satisfied
   when the owner replies, or a note only. Recommend the definition-of-done item.
5. **Release assignment.** The issue needs a release milestone before implementation
   (C10); that is the approver's step, not the plan's.

### D3. Recommended commit strategy

Three commits on the implement branch, in this order:

1. `git merge e207e594024ae849e0032d482692fa6f7644fe97 --no-ff`, message
   `chore(#33): merge upstream commit e207e59` (C2, C7). A dry run with
   `git merge-tree --write-tree` against the release branch comes first (C3).
2. `chore(#33): remove Dependabot config brought in by e207e59`, deleting
   `.github/dependabot.yml`, with a body bullet saying why (B3).
3. `docs(#33): add CHANGELOG entry for upstream sync`.

Keeping the deletion separate from the merge is B4. The CHANGELOG commit may be folded
into the deletion commit without harm; that is a plan-time choice.

### D4. New tests

No new tests. No function, parameter, export or config key changes, and the change is in
CI workflow files. The existing full Pester suite runs as the regression gate
(`tools/Invoke-Pester.ps1 src/tests/`) and the markdown linter runs on `CHANGELOG.md`.
The checks that matter for this issue are commands, not tests: the ancestry check, the
compare against `Azure:main` and the Dependabot-off confirmation (C1, B3).

### D5. Fast-track assessment

| Condition | Met | Evidence |
| --- | --- | --- |
| Size is XS | Yes | The Sizing estimate below is `XS`: one merge of a 3-file, 21-line commit, one file deletion and one CHANGELOG entry. |
| Type is fix, chore or docs | Yes | The type label is `type:chore`. |
| Named, uniform edit | Yes | The net diff names two workflow files and `CHANGELOG.md` (D1). Each workflow file gets the same class of edit, replacing a version reference with a pinned SHA. Caveats: the edits arrive through a merge and not by hand, and each file also receives one trivial extra edit (an end-of-file newline, a comment). |
| No public surface change | Yes | Only `.github/` files and `CHANGELOG.md` change; no function, parameter, `.psd1` export or `config/*.json` key is touched. |
| Fully reversible | Yes | One `git revert -m 1` of the merge commit undoes it; no data migration and no external side effect. |
| No new dependency | Yes | No `package.json` change and no new module import; the pinned actions are the ones the workflows already use. |

**The item meets all six conditions on this evidence.** Two points for the approver to
weigh: the C1 manual merge step is not something the fast-track guard checks, and the
owner wants to validate the merged content before the PR (B2), which a single-gate
compact plan could compress. The decision stays with `approve-ready-for-plan`.

### Sizing estimate

**Estimate:** XS

| Driver | Weight | Reasoning |
| --- | --- | --- |
| Merge `e207e59` by SHA | Low | One commit, three files, 21 lines, clean against `main` today (A1, A2). |
| Delete `dependabot.yml` | Low | One file; nothing in the workflows, tooling or docs refers to it. |
| CHANGELOG entry | Low | One entry following the precedent of `#1` and `#4`. |
| Verification steps | Medium | Full Pester suite, the ancestry check, the compare against `Azure:main`, a workflow dispatch and the owner's Dependabot-off check (C1, C4, B3). |
| Non-standard merge into the release branch | Medium | `--merge` must replace the skill's `--squash` for this one PR (C1). |

Primary uncertainty drivers:

- The release branch may carry changes to the two workflow files that conflict with the
  merge (C3).
- Upstream may merge more commits before implementation, changing what the owner expects
  to see (C2).
- The owner's validation and editing on the issue branch (B2) is open-ended and is not
  counted in this estimate.
- A squash merge by mistake would force a redo of the ancestry (C1).

Upgrade to `S` if the dry run against the release branch shows a conflict, or if the
owner decides to edit the workflow files or the pins during validation.
