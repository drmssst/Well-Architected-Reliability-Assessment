# Issue #32: Get-WAFOutage and Get-WAFResourceRetirement throw when impactMitigationTime is null

**Issue:** [#32](https://github.com/drmssst/Well-Architected-Reliability-Assessment/issues/32)
**Alias:** `0032-get-wafoutage-null-mitigation-time`
**Investigation:** [0032-get-wafoutage-null-mitigation-time-investigation.md](./0032-get-wafoutage-null-mitigation-time-investigation.md)

---

## Implementation plan — Issue #32: Get-WAFOutage and Get-WAFResourceRetirement throw when impactMitigationTime is null

### Phase A — Scope and approach

**Core change.** In `New-WAFResourceRetirementObject` and `New-WAFOutageObject`, `$EndTime`
becomes `[Parameter(Mandatory = $true)] [AllowNull()] [Nullable[datetime]]`, and the output
line yields `''` when it is null and the `yyyy-MM-dd HH:mm:ss` string otherwise (investigation
B1, B2, B6). An event with no `impactMitigationTime` then produces an object with an empty
`EndTime` instead of ending `Get-WAFResourceRetirement` before it returns, which today loses
the retirement data of every subscription in the call (A1).

**What it delivers.**

- Four new Pester cases, two per test file, on two new fixtures: a builder case with a
  null `EndTime`, and a `Get-*` case fed by an event that has no `impactMitigationTime`
  next to one that has (B7).
- The two platyPS pages regenerated, a `CHANGELOG.md` `### Patch` entry, and a `FORK.md`
  row and section for `v1.0.6-eoa.3` (B8).

**Out of scope, settled in the investigation.**

- Hardening of `StartTime`, `LastUpdateTime`, `Summary`, `Header`, `Description` and
  `ImpactedService` (B3).
- Per-event failure isolation in the `Get-*` functions (B4).
- Any change to the two `$filter` query strings or a client-side check of `eventType`,
  `eventSubType` and `status` (B5), which becomes its own issue.
- The analyzer, the reports generator, `wara.psm1` and both `.psd1` files (A3).
- Cutting the `v1.0.6-eoa.3` tag, which happens at release time (B8).

**Survey findings.**

- *Source:* the declarations and output lines sit where the investigation recorded them,
  `retirement.psm1` lines 168 and 195 and `outage.psm1` lines 241 and 268. Both callers
  pass `properties.impactMitigationTime` unchanged (lines 79 and 151).
- *Tests:* the two test files hold nine tests that need no change. Every fixture event has
  an `impactMitigationTime`, so nothing covers the null case. The fixtures are
  `restApiSingleResponseData.json` and `restApiMultipleResponseData.json` in each of
  `src/tests/data/retirement` and `src/tests/data/outage`; the largest is 45 KB.
- *Docs:* the only pages that mention `EndTime` are
  `docs/outage/New-WAFOutageObject.md` and `docs/retirement/New-WAFResourceRetirementObject.md`.
  No other page in `docs/`, `README.md` or `FORK.md` describes the old behaviour.
- *In-flight docs:* no other doc in `issues/` is invalidated. The only reference to these
  functions is `0003-surface-skipped-resources-plan.md`, which mocks
  `Get-WAFResourceRetirement` and is unaffected.
- *Sub-issues:* not warranted. The change is one small, uniform edit in two modules plus
  its tests and records. The `$filter` follow-up is raised separately (B5).

**Decisions for you.** The investigation deferred six choices to planning (D2). Each has a
recommendation; the rest of the plan is written on the recommended answers, so say which
ones to change.

| # | Decision | Recommendation | Why |
| --- | --- | --- | --- |
| 1 | Fixture shape: copy a full event from an existing fixture and delete `impactMitigationTime`, or a minimal event | Minimal event that carries every property the callers read (`name`, `status`, `lastUpdateTime`, `impactStartTime`, `level`, `title`, `summary`, `header`, `impact.impactedService`, `description`) with short values, one event without `impactMitigationTime` and one with it | A full event brings 15 KB of description text for no extra coverage, because the builders read only those properties. The existing fixtures stay untouched either way. |
| 2 | Help text: change `.PARAMETER EndTime` in both modules to say it may be null when the event has not ended | Yes | It documents the new behaviour where users read it and flows into the regenerated pages. |
| 3 | `FORK.md` timing: the `eoa.3` row and section in the fix, or as a second `docs(#32)` change after the fix merges | Second change after the fix merges, as for #22 and #26 | The row needs the merge commit, which does not exist until then. The fix then carries no placeholder. |
| 4 | Doc regeneration: install platyPS and run `.github/scripts/Generate-Documentation.ps1 -moduleName outage` and `-moduleName retirement`, keep only the two `New-*` pages | Yes. If the generator leaves the type line unchanged, edit only the help text by hand | The pages are generated, so a hand edit would be overwritten by the next run (B8). Phase B records the fallback. |
| 5 | Test placement: the new cases in the existing `Context` blocks, or a new `Context` named for the null end time | A new `Context` named for the null end time in each of the two existing `Describe` blocks | It keeps the current cases untouched and names what the cases prove. |
| 6 | Live check of C1: run `Get-WAFResourceRetirement` against a subscription that holds the open event | A manual test you run if you have such a subscription, with the result noted on the PR. It does not block the PR. A second failing property becomes its own issue | Nothing in the repository can reproduce the live event, and the investigation could not confirm that other properties are present for it (A4, C1). |

**Sizing.** The investigation estimated `S`. Nothing in the survey changes that.

---

### Phase B — Document impact

The rows below follow the recommended answers to the Phase A decisions: help text updated
(2), `FORK.md` as a second change (3), and generated pages from platyPS (4).

### Affected documents

| File | Change needed |
| ---- | ------------- |
| `CHANGELOG.md` | Add a `patch` entry under `[Unreleased]` in `### Patch`, citing #32. It states that an event with no `impactMitigationTime` now yields an object whose `EndTime` is an empty string instead of ending the call, that `New-WAFOutageObject` now accepts `$null` for `-EndTime`, and that no function or parameter is removed. |
| `docs/retirement/New-WAFResourceRetirementObject.md` | Regenerated with `.github/scripts/Generate-Documentation.ps1 -moduleName retirement`: the `-EndTime` syntax entry, the `Type:` line and the help text that says the value may be null. Keep only this page and any `-EndTime` text it changes; discard unrelated pages the generator rewrites. |
| `docs/outage/New-WAFOutageObject.md` | Same, regenerated with `-moduleName outage`. |
| `FORK.md` | A second change, `docs(#32): record v1.0.6-eoa.3 in FORK.md`, made after the fix merges and not part of the fix commit. It adds a `v1.0.6-eoa.3` row to the tag table with the fix's merge commit and a `### v1.0.6-eoa.3` section above `### v1.0.6-eoa.2`. The section says that `EndTime` is an empty string for an event with no mitigation time, that no exported function is removed, and cites the source files and the fork PR. The tag is cut at release time. |

No other document changes. The `0003-surface-skipped-resources-plan.md` plan is the only
in-flight doc that names these functions, and it only mocks `Get-WAFResourceRetirement`,
so its assumptions hold. If the generator leaves the `Type:` line unchanged for
`Nullable[datetime]`, only the help text on the two pages is edited by hand (decision 4).

### Affected source files

| File | Change needed |
| ---- | ------------- |
| `src/modules/wara/retirement/retirement.psm1` | `$EndTime` declaration (line 168) becomes `[AllowNull()] [Nullable[datetime]]` with `Mandatory` kept. The output line (195) yields `''` when null and the formatted string otherwise. `.PARAMETER EndTime` help (line 116) says the value may be null when the event has not ended. |
| `src/modules/wara/outage/outage.psm1` | The same three edits: declaration (241), output line (268) and help (189). |
| `src/tests/retirement/retirement.tests.ps1` | New `Context` in `New-WAFResourceRetirementObject` with a null `EndTime` builder case. New `Context` in `Get-WAFResourceRetirement` with a case on the new fixture. |
| `src/tests/outage/outage.tests.ps1` | New `Context` in `New-WAFOutageObject` with a null `EndTime` builder case. New `Context` in `Get-WAFOutage` with a case on the new fixture. |
| `src/tests/data/retirement/restApiNullMitigationTimeResponseData.json` | New minimal fixture with two events: the first has no `impactMitigationTime`, the second has one. |
| `src/tests/data/outage/restApiNullMitigationTimeResponseData.json` | New minimal fixture with the same shape. |

Not changed: `wara.psm1`, the analyzer and reports generator, both `.psd1` files
(`FunctionsToExport` stays as it is), the existing fixtures and both query strings.

### Version impact

**Classification:** `patch`

| Term | Meaning |
| ---- | ------- |
| `major` | Breaking — existing consumers must update |
| `minor` | Additive, non-breaking new capability |
| `patch` | Invisible to consumers — bug fix, doc correction |

**Rationale:** This is a bug fix: for an event with no mitigation time the builders threw,
and they now return an object. `Nullable[datetime]` accepts everything `[datetime]` did,
so no existing caller breaks. It is not strictly invisible: the exported
`New-WAFOutageObject` accepts `$null` for `-EndTime`, and a consumer of `retirements` can
now see an empty `EndTime`, which the `CHANGELOG.md` and `FORK.md` entries state (C3).

---

### Phase C — Testing requirements

Only new tests are listed. The nine existing tests in the two files passed on this branch
before any change (9 of 9) and must keep passing unchanged; none is edited. The wara-level
tests mock `Get-WAFResourceRetirement`, so they cannot reach this code and are not touched.
No analyzer test is added, because the analyzer does not read `EndTime`.

Each new case needs a mocked `Invoke-AzureRestApi` (`-ModuleName retirement` or `outage`)
where it calls a `Get-*` function, and each fails today: the builder case on the
`[datetime]` binding error and the `Get-*` case on the same error raised from the caller.

#### New fixtures

| File | Content |
| ---- | ------- |
| `src/tests/data/retirement/restApiNullMitigationTimeResponseData.json` | A Resource Health `value` array of two events with short text values. Event 1 has no `impactMitigationTime`. Event 2 has one. Both carry every property the caller reads: `name`, `properties.status`, `lastUpdateTime`, `impactStartTime`, `level`, `title`, `summary`, `header`, `impact.impactedService` and `description`. |
| `src/tests/data/outage/restApiNullMitigationTimeResponseData.json` | The same shape, for `Get-WAFOutage`. |

#### New test cases

| Test file | Block | Case | Validates | Expected outcome | New or modified |
| --------- | ----- | ---- | --------- | ---------------- | --------------- |
| `src/tests/retirement/retirement.tests.ps1` | `Describe 'New-WAFResourceRetirementObject'`, new `Context 'When EndTime is null'` | `Should return a RetirementObject with an empty EndTime` | The builder binds a `$null` `EndTime` and formats it as empty. The `Context` builds the same parameter set as the existing one, with `EndTime = $null`, and one impacted service. | No throw. `EndTime` is exactly `''`. `Subscription`, `TrackingId`, `Status`, `LastUpdateTime`, `StartTime`, `Level`, `Title`, `Summary`, `Header`, `ImpactedService` and `Description` equal the expected values, formatted as in the existing cases. | New |
| `src/tests/retirement/retirement.tests.ps1` | `Describe 'Get-WAFResourceRetirement'`, new `Context 'When an event has no impactMitigationTime'` | `Should return both events and give the open event an empty EndTime` | One event with no mitigation time does not cost the call its other results (A1). The mock returns the new fixture for one subscription ID. | No throw. Two objects return, in fixture order. The first has `EndTime` exactly `''`. The second has `EndTime` equal to its `impactMitigationTime` formatted `yyyy-MM-dd HH:mm:ss`. Both carry the fixture's `TrackingId` and `Subscription`. | New |
| `src/tests/outage/outage.tests.ps1` | `Describe 'New-WAFOutageObject'`, new `Context 'When EndTime is null'` | `Should return an OutageObject with an empty EndTime` | The same builder contract for the exported `New-WAFOutageObject`. | As for the retirement builder case, with the outage property names and fixture text. | New |
| `src/tests/outage/outage.tests.ps1` | `Describe 'Get-WAFOutage'`, new `Context 'When an event has no impactMitigationTime'` | `Should return both events and give the open event an empty EndTime` | The same caller path for `Get-WAFOutage`, which no collector code reaches today (A2). | As for the retirement caller case, with `Get-WAFOutage -SubscriptionIds`. | New |

Notes for the implementer:

- Expected values are computed in the test from the fixture, with `ToString('yyyy-MM-dd HH:mm:ss')` on the parsed dates, as the existing cases do, so the cases do not depend on the machine's time zone. The expected `EndTime` for the open event is the literal `''`, not a computed value.
- The new `Context` blocks define their own `BeforeAll` and `BeforeEach` set-up and do not share state with the existing ones.

#### Manual verification

Not a Pester test and not a blocker for the PR. The mocked cases cannot show that the live
API sends no other missing property for an open event (C1). If you have a subscription that
holds the open `EmergingIssues` event from the issue (`YG6T-SK8`), run
`Get-WAFResourceRetirement -SubscriptionId <id>` against it and check that it returns
objects, that the open event is among them, and that its `EndTime` is `''`. If you also
run `Start-WARACollector` for that subscription, `retirements` in the JSON output should
hold the same event with `"EndTime": ""`. A second parameter that still throws becomes
its own issue. No testbed artifact is involved.

---

### Phase D — Acceptance criteria

### Acceptance criteria

- [x] **D1. Builders accept a null end time.** `New-WAFResourceRetirementObject` and
  `New-WAFOutageObject`, called with `-EndTime $null` and every other parameter set,
  return a `PSCustomObject` whose `EndTime` is exactly `''` and whose other properties are
  unchanged.
- [x] **D2. A present end time is unchanged.** With a real date the builders still return
  `EndTime` formatted `yyyy-MM-dd HH:mm:ss`, and the nine existing tests in
  `retirement.tests.ps1` and `outage.tests.ps1` pass without edits.
- [x] **D3. One open event no longer costs the call its results.** Given a response in
  which one event has no `impactMitigationTime`, `Get-WAFResourceRetirement` and
  `Get-WAFOutage` each return an object for every event, in response order. The event
  without the property has `EndTime` `''` and the other keeps its formatted date.
- [x] **D4. The declaration is exactly the decided one.** In both modules `$EndTime` is
  `[Parameter(Mandatory = $true)] [AllowNull()] [Nullable[datetime]]`, so a call that omits
  `-EndTime` still fails to bind. The diff changes no other parameter declaration.
- [x] **D5. Nothing outside the declared scope changes.** The diff touches no query string,
  no `.psd1` file, no `wara.psm1`, no analyzer or reports file and no existing fixture.
  Every file it does touch is in the Affected documents or Affected source files tables.
- [x] **D6. Help and generated pages match the code.** `.PARAMETER EndTime` in both modules
  says the value may be null when the event has not ended. The two regenerated pages show
  the new `-EndTime` syntax and the same help text, and no page other than those two
  changes.
- [x] **D7. The release record states the behaviour.** The `CHANGELOG.md` entry is under
  `[Unreleased]` in `### Patch`, cites #32, says that `EndTime` is an empty string for an
  event with no mitigation time, and says that `New-WAFOutageObject` now accepts `$null`
  for `-EndTime`.
- [ ] **D8. After the fix merges, `FORK.md` records `v1.0.6-eoa.3`.** A separate
  `docs(#32)` change adds the tag-table row with the fix's merge commit and a
  `### v1.0.6-eoa.3` section above `### v1.0.6-eoa.2` that carries the same statements as
  D7. This item is met after the PR merges, not at PR time.

### D9. Sizing estimate

**Estimate:** S

The module edits are a dozen lines across two files, but the issue touches ten files
across code, tests, fixtures, generated docs and release records, which is more than the
`XS` definition in `.github/FAST_TRACK_CRITERIA.md` describes as about an hour.

| Driver | Weight | Reasoning |
| ------ | ------ | --------- |
| Module edits in `outage.psm1` and `retirement.psm1` | Low | The same declaration, output-line and help-text edit in each file (Phase B, Affected source files rows 1 and 2). |
| Four new tests and two new fixtures | Medium | Two test files each gain two `Context` blocks, and the `Get-*` cases need a fixture that mirrors the API response (Phase C). |
| Regenerating the two docs pages | Medium | platyPS is not installed in this environment and the generator is a manual step. What it writes for `Nullable[datetime]` is unknown, and it may rewrite unrelated pages that must be discarded (Phase B, Affected documents rows 2 and 3). |
| `CHANGELOG.md` and the post-merge `FORK.md` change | Low | One entry, then one table row and section, following the #26 pattern. |
| Verification beyond the mocked tests | Low | The live check needs a subscription that holds the open event, and it does not block the PR. |

**Primary uncertainty drivers:**

- What platyPS writes for `Nullable[datetime]`, and whether it rewrites unrelated pages.
- Whether the live check shows a second property that throws and must be hardened in the
  same release.
- Any Pester or `Az.Accounts` set-up needed to run the new `Get-*` cases locally. The
  baseline run of the existing tests on this branch passed without any, which lowers this.

Upgrade to M if the live check shows a second property that must be hardened in the same
release, or if the generator output needs more than a review and discard of extra pages.

---

### Phase E — Definition of done

### Definition of done

- [ ] All acceptance criteria verified
- [x] All affected documents updated
- [x] All tests in Testing Requirements written and passing
- [x] Full PowerShell suite (`tools/Invoke-Pester.ps1 src/tests/`) green
- [x] Manual smoke test passed (verify behavior against testbed artifacts, where applicable)
  — no open event exists in any of the author's 135 subscriptions, so it was verified
  by simulation: a real response with `impactMitigationTime` removed returned
  `EndTime = ''` from both functions without throwing
- [x] CHANGELOG entry added with correct classification
- [x] All modified Markdown files pass lint
- [x] PR opened targeting the release branch (#35)
- [x] The two regenerated docs pages differ from the base only in `-EndTime` text, and any
  other page the generator rewrote was discarded
- [ ] After the fix merges, the `docs(#32)` change that records `v1.0.6-eoa.3` in
  `FORK.md` is opened (D8)

Notes on how the standard items apply to this issue:

- *All affected documents updated* covers `CHANGELOG.md` and the two regenerated pages at PR
  time. `FORK.md` is the one affected document that cannot be updated until the fix
  merges, which is what the last item tracks.
- *Manual smoke test* is the live check in Phase C. It is met when you reply that you ran
  it, or that you have no subscription with the open event, and it does not block the PR.
  No testbed artifact applies to this change.

---

## Reflection

**Estimate:** `S`

**Actual:** About right, slightly easier. The edits and tests went smoothly, and the only friction was the docs generator.

**Drivers that materialised:**

- Module edits in `outage.psm1` and `retirement.psm1`: low, as predicted. The same three
  edits in each file.
- Four new tests and two new fixtures: easier than the medium weight predicted. All four
  passed first run, and reverting each module made exactly the two new cases in its test
  file fail.
- Regenerating the two docs pages: materialised. platyPS was not installed and
  `Generate-Documentation.ps1` failed on the existing pages' `## OUTPUTS` section, so
  fresh pages were generated to a temp folder and diffed. The type stays `DateTime`, so
  only the help text was edited by hand, as the plan's fallback expected.
- `CHANGELOG.md` and the post-merge `FORK.md` change: low. `FORK.md` is deferred as
  planned.
- Verification beyond the mocked tests: did not resolve. No open event exists in any of
  135 subscriptions, so the check was a simulation, and the second-property risk stays
  open.

**Surprises (not in sizing estimate):**

- The generator's parse failure on the existing pages' `## OUTPUTS` section is
  pre-existing and affects anyone running it, so a follow-up issue may be worth raising.
- AC D6 promised "the new `-EndTime` syntax", but the generator does not change it for
  `Nullable[datetime]`.
- The plan and investigation docs sat in `backlog/` although the milestone is
  `release/20261213`, so they were moved.
- The first `git push` needed `--set-upstream`.

**Revised size verdict:** Same size, `S`. No upgrade to `M`, because the check found
nothing that needed hardening.

---
