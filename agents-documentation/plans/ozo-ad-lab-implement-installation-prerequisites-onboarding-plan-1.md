# OZO AD Lab Implement Installation Prerequisites: onboarding plan (variant 1)

Author: Pshelly, 2026-12-04. Status: draft, awaiting the human's review.

## Context

`ozo-ad-lab-implement-installation-prerequisites.ps1` (v1.1.2, GPL-2.0, published to the PowerShell Gallery) prepares a Windows host for the OZO AD Lab: Hyper-V, Hyper-V Administrators membership, the `OZO AD Lab NAT` switch and NAT, and a check for the customised ISOs. It is step 3 of the family:

1. OZO-AD-Lab-Implement-Customization-Prerequisites (ADK, lab resources, Microsoft ISOs)
2. OZO-AD-Lab-Customize-ISOs (builds the two customised ISOs)
3. **this repo** (host prerequisites)
4. OZO-AD-Lab-Create-VMs (creates the two VMs)
5. OZO-AD-Lab-Install-VMs (empty placeholder so far)

Because it's published, every change must keep existing parameters, defaults and behaviour (global backwards-compatibility rule). New behaviour goes behind opt-in switches.

## (a) Read and understand

Order:

1. `../README.md` and `../CHANGELOG.md`.
2. The script, top to bottom (done once 2026-12-04; re-read with the questions below).
3. The write-up page it automates: https://onezeroone.dev/active-directory-lab-part-iii-installation-prerequisites/
4. The OZO module functions it calls (`Get-OZOUserInteractive`, `Get-OZOYesNo`) and OZOLogger's `New-OZOLogger` and `.Write()` overloads, from the installed modules (OZO 1.7.0, OZOLogger 1.1.0).
5. `~/Git/Orchestrator/claude/labs/ozo-ad-lab.md` for the target state.
6. The sibling OZO-AD-Lab-Implement-Customization-Prerequisites script, to map the duplicated methods.

Questions to answer:

- Which editions does it claim to support (5.1, 7, both)? Nothing declares it.
- Why do both prerequisite scripts enable Hyper-V and create the switch? Should shared code move into the OZO module?
- What does the human expect on a second run (idempotency): skip quietly, repair, or refuse?
- Where do the results go for the user? Only the One Zero One event log via OZOLogger; is a non-zero exit code or an output object wanted (opt-in)?

## (b) Initial code review (Pshelly)

Scope: the script, its comment-based help and `PSScriptInfo`. Checks:

- `Invoke-ScriptAnalyzer -Path . -Recurse` with default rules, then with a project `PSScriptAnalyzerSettings.psd1` if the human wants one. Baseline 2026-12-04: 3 Information (trailing whitespace), nothing at Warning or Error. PSScriptAnalyzer barely inspects class method bodies, so the manual review carries the weight.
- Correctness of each check against documented cmdlet output: `Get-WindowsOptionalFeature` (State vs presence), `RestartRequired`, `Get-LocalGroupMember`, `Get-NetAdapter` lookup by name.
- Idempotency and partial-failure paths (switch created but IP not assigned).
- Error handling: `-ErrorAction Stop` inside every `Try`, no silent `$false` returns.
- `Set-StrictMode`, `SupportsShouldProcess` for a script that changes the machine, typed and validated parameters (IP and subnet are untyped strings).
- 5.1 vs 7 compatibility of every module used.
- Testability: logic inside a class constructor can't be unit-tested without running it. Propose a seam that keeps the public interface (for example, guard the last line so tests can dot-source the script without running `Main`).

Early findings to confirm (details and line numbers in `../KNOWLEDGE.md`):

- **Must fix (likely):** Hyper-V "installed" check tests presence, not `State`.
- **Must fix (likely):** switch IP only assigned on first creation; re-run can't repair.
- **Should fix:** restart detection uses the wrong signal (hypothesis); silent failure when Hyper-V cmdlets aren't loaded; `Get-LocalGroupMember` outside `Try`; no exit code or output object.
- **Consider:** moving the duplicated methods into the OZO module; `Set-StrictMode`; parameter validation.

Output: one report grouped **must fix / should fix / consider**, each with `path:line`, why, and the fix as code. No code changes until the human approves.

## (c) Comments and documentation pass (Commela)

Ask Commela to check:

- House comment style (OZOTaskScheduler-PowerShell-Module): `# Determine if ...` above every `If`; typos such as "Determine if thefeature", "Determine if the user not is added", "Get-VMSwtich".
- Comment-based help: `.SYNOPSIS` is "See description."; add real synopsis and a `.NOTES` for elevation; examples for non-default parameters.
- README: the Usage block omits value types; parameter table vs `.PARAMETER` text; links to the write-up still resolve; README credits section (credit the consultant and Pshelly from `agents-documentation/README.md`).
- CHANGELOG ordering and wording.

## (d) Tests

**CRITICAL: there is no automated test suite.** Per the global testing standard this is a critical missing element.

Proposed Pester 5/6 suite in `tests/`:

- `tests/Unit/ozo-ad-lab-implement-installation-prerequisites.Tests.ps1` runs on any workstation, unelevated, with no Hyper-V changes:
  - Mock `Get-OZOUserInteractive`, `Get-OZOYesNo`, `New-OZOLogger` (return an object whose `Write` records calls), `Get-WindowsOptionalFeature`, `Enable-WindowsOptionalFeature`, `Get-LocalGroupMember`, `Add-LocalGroupMember`, `Get-Command`, `Get-VMSwitch`, `New-VMSwitch`, `Get-NetAdapter`, `New-NetIPAddress`, `Get-NetNat`, `New-NetNat`, `Test-Path`, `Restart-Computer`.
  - Cases: feature disabled vs enabled vs missing; restart pending, user says yes or no; user already in group, added, add fails; switch absent, present, present-without-IP; NAT absent or present; ISOs present or missing; non-interactive session stops early; `Restart-Computer` never called without consent.
  - `#Requires -RunAsAdministrator` blocks loading the script unelevated. The test harness will need a seam (for example, extract the body or parse the class from the AST). Choosing that seam is part of M2 and must not change behaviour for Gallery users.
- `tests/Live/` (opt-in, tagged `Live`, excluded by default): a real run on a disposable Windows machine. The OZO AD Lab VMs are domain machines, not Hyper-V hosts, so a live run likely needs a separate disposable VM with nested virtualisation; raise with the human before building it.
- Run under both Windows PowerShell 5.1 and PowerShell 7 if both are claimed.
- Command to document once it exists: `Invoke-Pester -Path .\tests\Unit -Output Detailed`.

## Teammates

- **Linny:** Hyper-V host networking (internal switch plus `New-NetNat`, gateway address, conflicts with existing NATs; Windows allows only one NAT network per host in many builds) and whether `Microsoft-Hyper-V-All` is the right feature on every supported host edition.
- **PaulBlart:** low priority here; the script adds the current user to Hyper-V Administrators, which is effectively admin-equivalent on the host. Worth one line in the README's notes.
- **Contesta:** once M4's suite is meant to be complete, to run and audit it.
