# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Minor

- Report resources that receive no APRL verdict: `Start-WARACollector` adds a
  top-level `skippedResources` array to its output and writes one warning per run, in
  place of an error raised inside a class method. Because no error is raised,
  `-ErrorAction Stop` and a global `Stop` preference no longer end the run at the first
  such resource; use `-WarningAction Stop` for fail-fast. (#3)

### Patch

- Port Copilot issue-lifecycle tooling from `sfmc-tubfactory`: prompt files, PowerShell
  tools, config, and lint/dependency infra for the `raise → investigate → plan →
  implement → release` workflow. No changes to any function exported by the WARA
  PowerShell module. (#1)
- Add a fast-track route to the issue lifecycle for low-risk `XS` papercuts: a shared
  criteria file, a scan in `investigate-issue` and a decision in `approve-ready-for-plan`
  that flag eligible issues, a compact plan in `plan-issue`, a guard and escape in
  `implement-issue`, and the `lifecycle:fast-track` labels. No changes to any function
  exported by the WARA PowerShell module. (#4)
- Remove the PowerShell Gallery version check from `Start-WARACollector`,
  `Start-WARAAnalyzer` and `Start-WARAReport`. The three commands no longer query
  PowerShell Gallery for a newer module version and no longer throw
  `Module is out of date.` when one exists or the gallery is unreachable, and the
  `Checking Version..` line is no longer printed. On machines without internet access,
  install ImportExcel ahead of time, because the analyzer and report scripts still try to
  install it from PowerShell Gallery when it is missing. No changes to any function
  exported by the WARA PowerShell module. (#26)
- Sync upstream commit `e207e59` (Azure/Well-Architected-Reliability-Assessment#199):
  the GitHub Actions in `pestertests.yml` and `powershell.yml` are pinned to commit
  SHAs, and those pins are kept. The `.github/dependabot.yml` the commit adds is
  removed, because Dependabot is not wanted on this fork. No changes to any function
  exported by the WARA PowerShell module. (#33)
- Fix `Get-WAFResourceRetirement` and `Get-WAFOutage` throwing when an event has no
  `impactMitigationTime`, as with a Service Health event that is still open. Such an
  event now returns an object whose `EndTime` is an empty string, instead of ending the
  call before it returns and losing the retirement data of every subscription in it.
  `New-WAFOutageObject` now accepts `$null` for `-EndTime`. No function or parameter is
  removed. (#32)
