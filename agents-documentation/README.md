# Agent documentation: OZO AD Lab Implement Installation Prerequisites

A single interactive PowerShell script, `ozo-ad-lab-implement-installation-prerequisites.ps1`, published to the PowerShell Gallery. It prepares a Windows host to run the OZO AD Lab: it enables Hyper-V, adds the current user to Hyper-V Administrators, creates the `OZO AD Lab NAT` internal switch and NAT network, and checks that the two customised lab ISOs are in the Downloads folder. It automates Part III ("Installation Prerequisites") of the One Zero One AD Lab write-up.

These files carry project state between sessions. They're written for an
agent, but they're readable by the operator. They're maintained by the
`handoff` skill.

## Reading order for a new session

1. [STATUS.md](STATUS.md): where things stand and what to do next. Start here.
2. [PLAN.md](PLAN.md): goals and milestones, done and pending.
3. [KNOWLEDGE.md](KNOWLEDGE.md): facts, commands, pitfalls and expertise.
4. [DECISIONS.md](DECISIONS.md): why things are the way they are.
5. [SOURCES.md](SOURCES.md): research references.
6. [LOG.md](LOG.md): session history, if you need more context.

Approved plans are kept in [plans/](plans/), named
`<project>-<subject>-plan-<variant>.md`.

## Other project docs

- [../README.md](../README.md): user-facing description, parameters and usage.
- [../CHANGELOG.md](../CHANGELOG.md): release history (current version 1.1.2).
- [../ozo-ad-lab-implement-installation-prerequisites.ps1](../ozo-ad-lab-implement-installation-prerequisites.ps1): the script, with comment-based help and `PSScriptInfo`.
- Sibling repos in the same family (all in `~/Git/Orchestrator/`): OZO-AD-Lab (answer files and build scripts), OZO-AD-Lab-Implement-Customization-Prerequisites, OZO-AD-Lab-Customize-ISOs, OZO-AD-Lab-Create-VMs, OZO-AD-Lab-Install-VMs.
- Lab notes shared across projects: `~/Git/Orchestrator/claude/labs/ozo-ad-lab.md`.

## Contributors

Agents who have worked on this project, with their role. Each handoff adds
anyone new. Commela builds the credits in the repo's root README from this
list, so keep it accurate and don't remove past contributors.

- Claude (consultant): onboarding setup and coordination
- Pshelly: PowerShell expert; onboarding plan; code review and merge design (2026-12-05)
- Commela: documentation and comment review (2026-12-05)
- Lawra: licensing and deprecation review (2026-12-05)
- Contesta: confirmed there are no tests (2026-12-05)
