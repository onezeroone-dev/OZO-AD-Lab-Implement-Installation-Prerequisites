# Knowledge

Labels: **Verified** (observed or tested, with evidence) · **Inferred**
(reasoned, not tested) · **Hypothesis** (to be tested)

## Environment and commands

- **No automated test suite exists.** There is no `tests/` folder and no Pester file in the repo. **Verified** (2026-12-04, repo listing).
- Lint: `Invoke-ScriptAnalyzer -Path .\ozo-ad-lab-implement-installation-prerequisites.ps1` (default rules). On 2026-12-04 it reported only 3 Information-level `PSAvoidTrailingWhitespace`; no Warning or Error. **Verified** (PSScriptAnalyzer 1.25.0, PowerShell 7.6.10). PSScriptAnalyzer sees little inside class methods, so a clean run says little about this script. **Inferred**.
- The script parses without errors. **Verified** (2026-12-04, `[System.Management.Automation.Language.Parser]::ParseFile`).
- Local tooling on the workstation: Pester 6.2.0, PSScriptAnalyzer 1.25.0, OZO 1.7.0, OZOLogger 1.1.0. **Verified** (2026-12-04, `Get-Module -ListAvailable`).
- Running the script for real needs an elevated, interactive session and changes the machine (Hyper-V feature, local group, virtual switch, NAT). Don't run it on the workstation for testing; use mocks, or the lab only if a real run is needed. **Inferred** from the code.

## Architecture and key facts

- One script, version 1.1.2 (`PSScriptInfo` and CHANGELOG agree). `#Requires -Modules @{ModuleName="OZO"; ModuleVersion="1.7.0"},OZOLogger -RunAsAdministrator`; no `#Requires -Version`. **Verified**.
- All logic lives in a `Main` class whose constructor does the work; the last line is `[Main]::new(...) | Out-Null`. Steps: interactive-session check (`Get-OZOUserInteractive`), enable the feature, offer a restart (`Get-OZOYesNo`), add the current user to the local group, create the internal switch, assign the host IP, create the NAT, and check the ISOs exist. Results go only to OZOLogger; the script outputs nothing and always exits 0. **Verified** (reading the script).
- Defaults: feature `Microsoft-Hyper-V-All`, switch and NAT name `OZO AD Lab NAT`, host IP `172.16.1.1/24`, subnet `172.16.1.0`, ISOs `%USERPROFILE%\Downloads\OZO-AD-Lab-Client.iso` and `...-Server.iso`. These must match the lab's answer files and the other scripts. **Verified**.
- The methods `InstallFeature`, `RestartRequired`, `ManageLocalGroup` and `CreateVMSwitch` are copied almost verbatim in OZO-AD-Lab-Implement-Customization-Prerequisites. **Verified** (side-by-side read).

## Pitfalls and fixes

- `[Boolean](Get-WindowsOptionalFeature -Online -FeatureName $FeatureName)` (script line 123) is true whenever the feature *exists*, including when its `State` is `Disabled`, so the script may never enable Hyper-V. The check should test `.State -eq 'Enabled'`. **Inferred** (high confidence, from the cmdlet's documented output object); verify in an elevated shell.
- `RestartRequired` (line 144) compares the feature's `RestartRequired` property to `"Required"`. That property describes whether the feature *can* need a restart, not whether one is pending; `State -eq 'EnablePending'` or the `RestartNeeded` on `Enable-WindowsOptionalFeature`'s result is the reliable signal. **Hypothesis**: check the values on a host with Hyper-V freshly enabled.
- In `CreateVMSwitch` (lines 185-196) the host IP is only assigned inside the "switch doesn't exist yet" branch. If the switch is created but the IP assignment fails, a re-run skips the IP and the NAT is created without a host gateway address. **Inferred** from the control flow.
- `CreateVMSwitch` returns `$false` with no log message when `Get-VMSwitch` isn't available (Hyper-V not yet enabled, lines 209-212). **Verified** (reading).
- `Get-LocalGroupMember` (line 162) runs outside `Try` and is known to fail on groups containing unresolvable SIDs. **Inferred**.

## Developed expertise

- None yet beyond the observations above.

## Hypotheses to test

- The script runs under PowerShell 7 as well as 5.1 (it uses the `Hyper-V`, `NetNat`, `NetTCPIP`, `Dism` and `Microsoft.PowerShell.LocalAccounts` modules). **Hypothesis**: run the Pester suite under both once it exists.
