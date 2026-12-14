# Investigation: #32 — Get-WAFOutage and Get-WAFResourceRetirement throw when impactMitigationTime is null

**Issue:** [#32](https://github.com/drmssst/Well-Architected-Reliability-Assessment/issues/32)
**Alias:** `0032-get-wafoutage-null-mitigation-time`
**Branch:** `investigate/issue-32-nullable-endtime-outage-retirement`
**Milestone:** `Backlog`

## Phase A — Findings

### Problem and desired outcome

`New-WAFOutageObject` and `New-WAFResourceRetirementObject` declare a mandatory
`[datetime] $EndTime`. The two `Get-*` callers pass the event's `impactMitigationTime`
straight through, and that property is absent for an event that has not ended, such as
an open `EmergingIssues` event. Parameter binding then throws
`Cannot process argument transformation on parameter 'EndTime'`, and the throw leaves
`Get-WAFResourceRetirement` before it returns anything. The collector loses the
retirement data for every subscription, not only the one holding the open event.

The desired outcome is that an event with no mitigation time produces an object with an
empty end time, that one such event no longer costs the other events or subscriptions
their results, and that the analyzer is confirmed to cope with the empty value. The
issue proposes to ship it as `v1.0.6-eoa.3`. The remainder of Phase A establishes what
is true today against that outcome so that the gap is clear and Phase B decisions are
grounded.

Prior art read first: the issue body and its one comment, the `## Fast-track scan`
comment (result `NOT FLAGGED`; rows 3 and 4 failed). No earlier investigation or
compact plan exists for this issue.

---

### A1. The defect reproduces, and it ends the whole call

Both object builders declare the parameter the same way and format it the same way:

| File | Parameter declaration | `ToString` on the value | Caller passes `impactMitigationTime` |
| --- | --- | --- | --- |
| [retirement.psm1](/C:/wt/wara/investigate/issue-32/src/modules/wara/retirement/retirement.psm1) | line 168 | line 195 | line 79, call at line 87 |
| [outage.psm1](/C:/wt/wara/investigate/issue-32/src/modules/wara/outage/outage.psm1) | line 241 | line 268 | line 151, call at line 159 |

Reproduction, run in this worktree with `Invoke-AzureRestApi` mocked through Pester
(`-ModuleName retirement`) and `Az.Accounts` loaded. The fixture is the repository's
`restApiMultipleResponseData.json` (3 events) with `impactMitigationTime` removed from
the second event, called for two subscription IDs:

```text
ParameterBindingArgumentTransformationException: Cannot process argument transformation on parameter 'EndTime'. Cannot convert null to type "System.DateTime".
at Get-WAFResourceRetirement, ...\retirement\retirement.psm1:87
```

The exception was raised even with `-ErrorAction SilentlyContinue`, so it is
terminating for the caller. `Get-WAFResourceRetirement` takes all subscription IDs in a
single call and accumulates results in `$retirementObjects`; the throw leaves the
function before `return`, so the objects already built for earlier events and
subscriptions are lost as well. This is what the issue calls the "batch".

The behaviour was not reproduced against the live API; the `YG6T-SK8` event in the
issue comes from the owner's report.

**Gap against desired outcome.** Nothing in either function tolerates a missing
mitigation time or isolates a failing event. The minimum change to stop the throw is in
the `New-*` parameter declaration and the `ToString` line; stopping one bad event from
costing the rest of the call is a separate, larger change (see A4).

### A2. Only the retirement path is on the collector's route

`Start-WARACollector` calls `Get-WAFOldOutage` for outages
([wara.psm1](/C:/wt/wara/investigate/issue-32/src/modules/wara/wara.psm1) line 509) and
`Get-WAFResourceRetirement` for retirements (line 514), then stores them as `outages`
and `retirements` (lines 564 and 565). `Get-WAFOldOutage` returns the raw
`name, properties` pairs and builds no object, so a null `impactMitigationTime` does
not hurt it. `Get-WAFOutage` and `New-WAFOutageObject` have no caller in
`src/modules` other than each other; they are reached only by direct use and by
`outage.tests.ps1`.

**Gap against desired outcome.** The issue states that the collection "fails outright".
That is true today for the retirement call only. The outage defect is real but latent,
and fixing it is for consistency and for anyone calling the exported functions directly.

### A3. The analyzer already copes with an empty or missing end time

The analyzer never reads `EndTime` from a retirement object. The retirement loop in
[2_wara_data_analyzer.ps1](/C:/wt/wara/investigate/issue-32/src/modules/wara/analyzer/2_wara_data_analyzer.ps1)
(lines 549 to 579) uses `ImpactedService`, `Description`, `Subscription`, `Title` and
`TrackingId`. A repository-wide search for `EndTime` outside the two modules, their
tests, their generated docs and test data finds no other reader, in the analyzer or in
the reports generator.

For outages the analyzer reads the raw `properties.impactMitigationTime` (line 845) into
`OutagesObj.MitigationTime`, a `[string]` property (line 160), and the existing
collector path already feeds it events whose property is absent. The retirement test
data (`src/tests/data/wara/test_retirementdata.json`) carries `EndTime` strings, but
nothing in `src/tests` exercises the analyzer.

**Gap against desired outcome.** The issue's "check that the analyzer copes" is
answered by reading: it does not consume the value, so an empty `EndTime` cannot break
it. No analyzer change is needed. Nothing automated proves it, but no new analyzer test
is implied either, since the field is unused.

### A4. Making the type nullable is not enough on its own

A `[datetime]` parameter fails on `$null` at type conversion. Tested on the installed
PowerShell (7.7.1):

| Declaration | Passing `$null` |
| --- | --- |
| `[Parameter(Mandatory)] [datetime]` | Throws `Cannot convert null to type "System.DateTime"` (the reported error) |
| `[Parameter(Mandatory)] [Nullable[datetime]]` | Still throws `Cannot bind argument to parameter 'E' because it is null` |
| `[Parameter(Mandatory)] [AllowNull()] [Nullable[datetime]]` | Binds; `$null` is detectable and a real date formats normally |

The mandatory check rejects `$null` independently of the type, so the issue's
"make `EndTime` nullable" needs `[AllowNull()]` as well, or `Mandatory` removed.

The same mandatory check applies to the other parameters the callers fill from event
properties. A `$null` or empty string passed to a mandatory `[string]` fails with
`Cannot bind argument to parameter ... because it is an empty string`, and `$null` or an
empty array passed to the mandatory `[string[]] $ImpactedService` also fails. `Summary`,
`Header`, `Description`, `ImpactedService`, `LastUpdateTime` and `StartTime` all come
from the same event properties. Whether the live API omits any of them for an open
`EmergingIssues` event was not checked; the issue reports only `impactMitigationTime`.

**Gap against desired outcome.** The change must include `[AllowNull()]` (or an
equivalent) to work at all. Whether to harden the other parameters in the same pass is
open, because a second missing property would reproduce the same total loss for the call.

### A5. The `$filter` seems not to select the event type

The retirement query sends
`$filter=(properties/eventType eq 'HealthAdvisory') and (properties/eventSubType eq 'Retirement') and (Properties/Status eq 'Active')`
(retirement.psm1 line 66). The outage queries send `properties/eventType eq
'ServiceIssue'` (outage.psm1 lines 65 and 138). Both are applied only on the server;
the code does not re-check `eventType`, `eventSubType` or `status` on the returned
events. The issue reports an `EmergingIssues` event returned by the retirement query,
which means the server is ignoring at least part of the filter.

The Microsoft Learn page for Events - List By Subscription Id describes `$filter` only
as "The filter to apply on the operation", with an example that filters on `service` and
`region`. It does not list `properties/eventType` or `properties/eventSubType` as
supported properties. The observation was not confirmed live.

**Gap against desired outcome.** If the filter is ignored, the retirement list contains
events that are not retirements, and that is also how the open event reached
`New-WAFResourceRetirementObject` at all. This is a separate defect from the null
handling. Fixing it would need a client-side check and changes what the collector
reports, so whether it belongs in #32 is a scope decision.

### A6. Tests, docs and release records

- [retirement.tests.ps1](/C:/wt/wara/investigate/issue-32/src/tests/retirement/retirement.tests.ps1)
  and [outage.tests.ps1](/C:/wt/wara/investigate/issue-32/src/tests/outage/outage.tests.ps1)
  hold 9 tests in total, all passing today. Every event in the fixtures under
  `src/tests/data/retirement` and `src/tests/data/outage` has an `impactMitigationTime`,
  so no test covers the null case. The wara-level tests mock
  `Get-WAFResourceRetirement` (`wara.tests.ps1` lines 120 and 232), so they cannot reach
  this code.
- `docs/outage/New-WAFOutageObject.md` and `docs/retirement/New-WAFResourceRetirementObject.md`
  show `[-EndTime] <DateTime>` (line 18) and `Type: DateTime` under `### -EndTime`
  (line 117). They are generated by platyPS through
  `.github/scripts/Generate-Documentation.ps1`, and the declaration change alters the
  generated text.
- `FunctionsToExport` in `outage.psd1` (lines 72 to 74) lists `New-WAFOutageObject`, so
  its parameter type is part of the exported surface. `retirement.psd1` (line 71)
  exports only `Get-WAFResourceRetirement`; `New-WAFResourceRetirementObject` is
  internal even though its page is in `docs/`.
- Fork versions follow `FORK.md`: `ModuleVersion` stays `1.0.6`, and the fork version
  lives in a `v<version>` tag and in the table of that file, which now ends at
  `v1.0.6-eoa.2`. `CHANGELOG.md` records entries under `[Unreleased]` in `### Minor`
  and `### Patch`, and each fork release has a `### v<version>` section in `FORK.md`
  when it changes the module.

**Gap against desired outcome.** The fix needs new test cases for the null path, a
regenerated pair of docs pages, a `CHANGELOG.md` entry and, for the release the issue
names, a `FORK.md` table row and section for `eoa.3`.

### A7. Open questions for Phase B

1. How is a missing end time represented in the returned object: an empty string, an
   explicit `$null`, or an omitted property? The issue proposes "an empty value".
   Which one do the JSON output and any consumer of `retirements` expect?
2. How is the parameter declared: `[AllowNull()] [Nullable[datetime]]` with `Mandatory`
   kept, or `Mandatory` dropped for `EndTime`?
3. Should the same hardening apply to the other parameters filled from event properties
   (`StartTime`, `LastUpdateTime`, `Summary`, `Header`, `Description`, `ImpactedService`),
   or is #32 limited to `EndTime`?
4. Should `Get-WAFResourceRetirement` and `Get-WAFOutage` isolate a failure per event,
   so that one bad event is reported and skipped instead of ending the call?
5. Is the `$filter` observation in scope for #32 (client-side check of `eventType`,
   `eventSubType` and `status`), or should it become its own issue? Can it be confirmed
   against the live API first?
6. Does the outage side get the same change even though the collector does not use
   `Get-WAFOutage`, and is the loosened parameter type on the exported
   `New-WAFOutageObject` acceptable as a non-breaking change?
7. Which test cases are needed: the object builders with a null `EndTime`, the `Get-*`
   functions with a fixture event that has no `impactMitigationTime`, or both, and
   should the fixtures be edited or a new fixture added?
8. What documentation and release records change with it: regenerated platyPS pages, a
   `CHANGELOG.md` entry, and the `FORK.md` row and section for `eoa.3`?

---

## Phase B — Approach decisions

Decisions B1, B3, B4 and B5 were put to the owner with a recommendation each and
accepted as recommended. B2, B6, B7 and B8 follow from the evidence in Phase A.

### B1. A missing end time becomes an empty string (resolves A7 question 1)

**Decision.** When `EndTime` is null, both builders set the `EndTime` property of the
returned object to `''`. A present value keeps the `yyyy-MM-dd HH:mm:ss` format.

**Rationale.** The property is a string in every case today, the issue proposes "an
empty value", and the analyzer does not read it (A3), so no consumer is known to depend
on another shape.

**Alternatives rejected.** An explicit `$null` would serialize to JSON `null` and change
the type seen by anyone reading the output. Omitting the property would make the object
shape vary by event.

### B2. Declare the parameter `[AllowNull()] [Nullable[datetime]]`, keep `Mandatory` (resolves question 2)

**Decision.** In both `New-*` functions, `$EndTime` becomes
`[Parameter(Mandatory = $true)] [AllowNull()] [Nullable[datetime]] $EndTime`, and the
output line becomes a null check that yields `''` or the formatted date.

**Rationale.** A4 showed that `Nullable[datetime]` alone still
fails the mandatory check. Keeping `Mandatory` keeps the caller obliged to pass the
value explicitly, so a caller that forgets the parameter still gets an error. A splatted
`$null` binds as tested.

**Alternatives rejected.** Dropping `Mandatory` would let a call omit `EndTime` without
noticing. A `[string]` parameter would move date parsing into the function body.

### B3. Limit the hardening to `EndTime` (resolves question 3)

**Decision.** `StartTime`, `LastUpdateTime`, `Summary`, `Header`, `Description` and
`ImpactedService` are left as they are.

**Rationale.** `EndTime` is the one field the issue evidences; nothing shows the live API
omits the others. Widening the change would alter more declarations, and the exported
`New-WAFOutageObject` surface, on speculation.

**Alternative rejected.** Allowing null or empty on every event-derived parameter.
If a second missing property turns up, it gets its own issue; Phase C records the risk.

### B4. No per-event failure isolation (resolves question 4)

**Decision.** `Get-WAFResourceRetirement` and `Get-WAFOutage` keep their current flow.

**Rationale.** Fixing `EndTime` removes the only observed trigger. A `try/catch` that
skips a bad event would turn a loud failure into silently missing data, and it needs its
own tests and a decision on how to report skipped events.

**Alternative rejected.** A per-event `try/catch` that writes a warning and skips the
event.

### B5. The `$filter` observation becomes a separate issue (resolves question 5)

**Decision.** #32 makes no change to either query string and adds no client-side check
of `eventType`, `eventSubType` or `status`. A new issue is raised for the filter after
this investigation is committed, citing A5.

**Rationale.** The observation cannot be confirmed without the live API, and a
client-side check changes which events the collector reports, which is a separate
behaviour change from the null fix. The null fix is needed whatever the filter does,
because an active event with no mitigation time can still be a valid retirement.

**Alternatives rejected.** Including the check in #32, or confirming against the live
API before deciding.

### B6. Both modules get the change (resolves question 6)

**Decision.** `outage.psm1` and `retirement.psm1` receive the same edit to the parameter
declaration and the output line.

**Rationale.** The issue names both, they share the defect and the code, and the exported
`New-WAFOutageObject` is callable on its own. Changing `[datetime]` to
`[Nullable[datetime]]` accepts everything the old type accepted, so existing callers
keep working; only the loosening is new. The module's `FunctionsToExport` is unchanged.

**Alternative rejected.** Fixing only the retirement side, which the collector uses,
and leaving the outage builder to fail the same way.

### B7. Tests (resolves question 7)

**Decision.**

- In `retirement.tests.ps1` and `outage.tests.ps1`, add one builder case with a `$null`
  `EndTime` that asserts `EndTime` is `''` and the other properties are unaffected.
- In the same files, add one `Get-WAFResourceRetirement` case and one `Get-WAFOutage`
  case fed by a new fixture whose two events are one without `impactMitigationTime` and
  one with it. Each asserts that both events come back and that only the first has an
  empty `EndTime`. The fixtures are new files under `src/tests/data/retirement` and
  `src/tests/data/outage`; the existing fixtures stay untouched.
- No analyzer test is added (A3).

**Rationale.** The builder case pins the contract; the `Get-*` case pins the
reported symptom, that one open event must not cost the others their results.

**Alternatives rejected.** Editing the existing fixtures would change what the current
tests expect. Testing only the builders would leave the caller path unproved.

### B8. Documentation and release records (resolves question 8)

**Decision.**

- Regenerate the two platyPS pages (`docs/outage/New-WAFOutageObject.md` and
  `docs/retirement/New-WAFResourceRetirementObject.md`) with
  `.github/scripts/Generate-Documentation.ps1`, so the `-EndTime` syntax and type
  reflect the new declaration.
- Add a `### Patch` entry to `CHANGELOG.md` under `[Unreleased]`, citing #32.
- Add a `v1.0.6-eoa.3` row and a `### v1.0.6-eoa.3` section to `FORK.md`. The row's
  commit is known only when the tag is cut, so how it is filled is left to planning; the
  tag itself is cut at release time, not in this issue.

**Rationale.** Each is an existing convention for a module change in this fork (A6).

**Alternative rejected.** Hand-editing the generated pages, which the next run of the
generator would overwrite.

---

## Phase C — Risks and prerequisites

### C1. A second missing property on the same event (risk, likelihood unknown)

**Mechanism.** After B2, `EndTime` binds, but `Summary`, `Header`, `Description`,
`ImpactedService`, `StartTime` and `LastUpdateTime` keep the mandatory check (A4). If the
live API omits any of them for an open event, `Get-WAFResourceRetirement` still throws
and the owner sees the same total loss under a different parameter name. The issue's
repro passes only `-EndTime $null` to the builder and reports no other failure, which
suggests the other fields were present on the event it used, but that is an inference,
not a check.

**Mitigation.** B3 deliberately leaves the other parameters alone. The failure is loud,
names the parameter and is cheap to extend later with the same declaration. Planning
should add a manual check to the verification steps: run `Get-WAFResourceRetirement`
against a subscription that holds the open event, if the owner has one, and record
the result. A second failure becomes its own issue.

### C2. An empty-string `impactMitigationTime` still throws (risk, low)

**Mechanism.** Tested against the chosen declaration: `$null` binds, but `''` fails with
`Cannot convert value "" to type "System.DateTime"`. The fix covers an absent property,
which is what the issue reports, not an empty one.

**Mitigation.** Accept and record. The Resource Health response is parsed with
`ConvertFrom-Json`, which gives `$null` for a missing or JSON-null property and a date
for a valid one, so an empty string would require the API to change shape. If it is ever
seen, the caller can coerce it to `$null`; that is not needed for #32.

### C3. Consumers see an empty `EndTime` for the first time (risk, low)

**Mechanism.** Until now a retirement or outage object could never carry an empty
`EndTime`: the builder threw instead. Consumers that vendor a tag and read the
`retirements` array, or call `New-WAFOutageObject` directly, may parse the value as a
date. The repository's analyzer and reports generator do not read it (A3), but external
consumers are unknown.

**Mitigation.** The `CHANGELOG.md` and `FORK.md` entries from B8 state that `EndTime`
is an empty string for an event with no mitigation time. The release is a patch
because the alternative for these events was an error.

### C4. Regenerating the documentation may touch more than two pages, or do nothing (risk, low)

**Mechanism.** `Generate-Documentation.ps1` runs `Update-MarkdownHelp` and
`Update-MarkdownHelpModule` over every module folder unless `-moduleName` is given, and
no workflow calls it, so it is a manual step. platyPS is not installed in this
environment, so it was not run here. Whether it writes `Type: DateTime` or a different
name for `Nullable[datetime]` is unknown until it runs; the pages may change only in the
`-EndTime` entries, or the type line may not change at all.

**Mitigation.** Planning should run it once per module with `-moduleName outage` and
`-moduleName retirement`, review the diff, and keep only the two `New-*` pages and any
`-EndTime` text it changes. If it rewrites unrelated pages, discard those. Installing
platyPS is a tooling step for the implementer, not a repository dependency.

### C5. Time zone and date format (false alarm)

The concern was that `Nullable[datetime]` might change how a present value formats.
It does not: `$EndTime.ToString('yyyy-MM-dd HH:mm:ss')` on a non-null
`Nullable[datetime]` returns the same string as on a `[datetime]` (tested during
Phase A with `2024-01-02` giving `2024-01-02 00:00:00`). The existing tests' expected
strings, built with the same format, therefore stay valid. The shift seen for a UTC
`Z` input is existing conversion behaviour of `[datetime]` binding and is not touched.

### C6. Prerequisites and follow-ups

- **No blocking prerequisite.** The change touches only `outage.psm1`,
  `retirement.psm1`, their tests and fixtures, two docs pages, `CHANGELOG.md` and
  `FORK.md`. `release/20261213` is already merged into this branch.
- **Follow-up issue (B5).** The `$filter` observation is raised as a separate issue,
  after the investigation is committed, so that its evidence (A5) is not lost. It does not
  block #32.
- **Release step outside this issue.** `v1.0.6-eoa.3` is cut at release time (B8).

---

## Phase D — Ready-to-plan summary

### D1. Files in scope

| File | Change | Basis |
| --- | --- | --- |
| [src/modules/wara/retirement/retirement.psm1](/C:/wt/wara/investigate/issue-32/src/modules/wara/retirement/retirement.psm1) | `$EndTime` declaration (line 168) and output line (195); `.PARAMETER EndTime` help (116) if D2 item 2 says so | B1, B2 |
| [src/modules/wara/outage/outage.psm1](/C:/wt/wara/investigate/issue-32/src/modules/wara/outage/outage.psm1) | Same edit: declaration (241), output line (268), help (189) | B1, B2, B6 |
| [src/tests/retirement/retirement.tests.ps1](/C:/wt/wara/investigate/issue-32/src/tests/retirement/retirement.tests.ps1) | One builder case with null `EndTime`; one `Get-WAFResourceRetirement` case on the new fixture | B7 |
| [src/tests/outage/outage.tests.ps1](/C:/wt/wara/investigate/issue-32/src/tests/outage/outage.tests.ps1) | One builder case with null `EndTime`; one `Get-WAFOutage` case on the new fixture | B7 |
| New fixture under `src/tests/data/retirement/` | Two events, one without `impactMitigationTime` | B7 |
| New fixture under `src/tests/data/outage/` | Two events, one without `impactMitigationTime` | B7 |
| `docs/retirement/New-WAFResourceRetirementObject.md` | Regenerated `-EndTime` syntax, type and help | B8, C4 |
| `docs/outage/New-WAFOutageObject.md` | Regenerated `-EndTime` syntax, type and help | B8, C4 |
| `CHANGELOG.md` | One `### Patch` entry under `[Unreleased]`, citing #32 | B8, C3 |
| `FORK.md` | `v1.0.6-eoa.3` table row and section, after the fix merges (D2 item 3) | B8 |

Not changed: `wara.psm1`, the analyzer and reports generator (A3), both `.psd1` files
(`FunctionsToExport` stays as it is), the existing fixtures, and both query strings (B5).

### D2. Decisions deferred to planning

1. **Fixture shape.** Option A: copy a full event from an existing fixture and delete
   `impactMitigationTime`, so the fixture is a realistic response. Option B: a minimal
   event with only the fields the builder needs. Option A is closer to the real API
   and costs a longer file.
2. **Help text.** Option A: change `.PARAMETER EndTime` in both modules to say it may be
   empty when the event has not ended, which flows into the regenerated pages. Option B:
   leave the help alone. Option A documents the new behaviour where users read it.
3. **`FORK.md` timing.** For #22 and #26 the fix commit carried the `CHANGELOG.md` entry,
   and a separate `docs(#N)` change added the `FORK.md` row with the fix's merge commit
   after it landed. Option A: follow that, with `FORK.md` as a second change after the
   fix merges. Option B: add the row in the fix with a placeholder commit.
4. **Documentation regeneration.** Option A: install platyPS and run the generator once
   per module (C4). Option B: if the generator's output for `Nullable[datetime]` turns out
   to leave the type line unchanged, edit only the help text by hand. The choice depends on
   what the generator writes.
5. **Test placement.** New cases in the existing `Context` blocks, or a new `Context`
   named for the null end time. Either keeps the current cases untouched.
6. **Live check (C1).** Whether the owner can run `Get-WAFResourceRetirement` against a
   subscription holding the open event, and how the result is recorded.

### D3. Commit strategy

Two changes, matching the #22 and #26 pattern:

1. `fix(#32): ...` with the two modules, the tests, the fixtures, the two regenerated
   pages and the `CHANGELOG.md` entry. The tests ship with the change they prove.
2. `docs(#32): record v1.0.6-eoa.3 in FORK.md`, after the fix merges and the tag
   commit is known.

The `v1.0.6-eoa.3` tag is cut at release time and is not part of this issue.

### D4. New tests required

Yes. Four new cases (two per test file) and two new fixtures, as set out in B7. No
existing test changes. The existing nine tests should keep passing; they passed before
the merge from `release/20261213` and were not re-run after it.

### Sizing estimate

**Estimate:** S

The module edits are about a dozen lines across two files, but the issue touches ten
files across code, tests, fixtures, generated docs and release records, which exceeds
what the `XS` definition in `.github/FAST_TRACK_CRITERIA.md` describes as about an hour.

| Driver | Weight | Reasoning |
| --- | --- | --- |
| Module edits in `outage.psm1` and `retirement.psm1` | Low | The same declaration and output-line edit in each, plus optional help text (D1 rows 1 and 2). |
| New tests and two fixtures | Medium | Four cases and two new fixture files in two test files (D1 rows 3 to 6); the `Get-*` cases need a fixture that mirrors the API response. |
| Regenerating the two docs pages | Medium | platyPS is not installed here and the generator is manual (C4); its output for `Nullable[datetime]` is unknown. |
| `CHANGELOG.md` and `FORK.md` | Low | One entry and one table row and section, following the #26 pattern (D3). |
| Verification beyond the mocked tests | Low | The live check (C1) depends on the owner having a subscription with the open event. |

**Primary uncertainty drivers:**

- What platyPS writes for `Nullable[datetime]`, and whether it rewrites unrelated pages.
- Whether the live check shows another missing property that needs hardening in the
  same release (C1).
- The fixture shape (D2 item 1) and any Pester or `Az.Accounts` set-up needed to run the
  new `Get-*` cases locally.

Upgrade to M if the live check shows a second property that must be hardened in the same
release, or if the generator output needs more than a review and discard of extra pages.
