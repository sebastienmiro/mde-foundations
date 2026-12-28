# Architecture

This document describes the structural choices behind the MDE Foundations baseline: groups, targeting and policy types. It follows the model of the [blog series](https://blog.sebastienmiro.fr/series/mde-foundations/) (in French).

## Design principles

**One device, one policy per profile.** For antivirus, global firewall configuration and ASR, a device receives a single policy. There is no common baseline to stack.

**Self-sufficient policies.** Each policy holds the whole configuration for its scope. Unassigning one policy removes nothing from the others.

**Orphan coverage.** A Windows device outside the expected groups receives the catch-all policies.

**Workstations and servers kept apart.** Their constraints differ, so their policies are separate from the start.

## Entra ID groups

| Group | Type | Content |
|---|---|---|
| MDE-Pilot-Workstations-Wave1 | Static | About 10% of workstations, varied profiles |
| MDE-Pilot-Workstations-Wave2 | Static | About 30% more, once Wave1 is validated |
| MDE-Production-Workstations | Dynamic | All workstations (`WRK-` prefix) |
| MDE-Pilot-Servers-Wave1 | Static | 2 to 5 non-critical servers |
| MDE-Pilot-Servers-Wave2 | Static | A few more servers, varied roles |
| MDE-Production-Servers | Dynamic | All servers (`SRV-` prefix) |

A pilot device remains a member of the production group. Assignment exclusions keep it from receiving both policies. Wave groups are emptied at the end of each deployment cycle.

Workstation dynamic rule:

```
(device.deviceOSType -eq "Windows") and (device.displayName -startsWith "WRK-")
```

Server dynamic rule:

```
(device.deviceOSType -startsWith "Windows") and (device.displayName -startsWith "SRV-")
```

Servers managed through Security Management for MDE report `Windows Server` in `deviceOSType`. A `-eq "Windows"` rule would leave them out of the group.

## Windows-Only assignment filter

`All Devices` also contains iOS, Android and macOS devices. The `Windows-Only` filter restricts policies to Windows devices. Create it in `intune.microsoft.com > Devices > Filters`, platform `Windows 10 and later`:

```
(device.deviceTrustType -ne "Azure AD registered")
```

The platform already restricts the filter to Windows. The rule also leaves out personal devices that are only registered in Entra ID.

Assignment filters are not supported on devices managed through Security Management for MDE, which ignore them ([Microsoft documentation](https://learn.microsoft.com/en-us/intune/intune-service/protect/mde-security-integration)). The documentation does not state whether `All Devices` contains these devices either. Before relying on the catch-all for an orphan server, check it on a test server outside the six groups. If it does not receive the policy, add it to a server group.

## Policy types

| Type | Target | Policies |
|---|---|---|
| Universal | All Devices + `Windows-Only` | MDE-EDR-Onboarding, MDE-ASR-Audit-Plus-LSASS (at first) |
| Catch-all | All Devices + `Windows-Only`, excluding the 6 groups | MDE-AV-CatchAll, MDE-FW-CatchAll |
| Specific | One scope, pilots excluded from production | All others |

```mermaid
flowchart TD
    A[Windows device] --> B{Workstation Wave1 or Wave2?}
    B -->|Yes| C[Pilot workstation policies]
    B -->|No| D{Production workstations?}
    D -->|Yes| E[Production workstation policies]
    D -->|No| F{Server Wave1 or Wave2?}
    F -->|Yes| H[Pilot server policies]
    F -->|No| I{Production servers?}
    I -->|Yes| J[Production server policies]
    I -->|No| K[Orphan: catch-all policies]

    style C fill:#ffe8cc
    style E fill:#d4f4d4
    style H fill:#ffe8cc
    style J fill:#d4f4d4
    style K fill:#fff4cc
```

## Assignment matrix

| Policy | Include | Exclude |
|---|---|---|
| MDE-EDR-Onboarding | All Devices + `Windows-Only` | none |
| MDE-AV-CatchAll | All Devices + `Windows-Only` | the 6 groups |
| MDE-AV-Workstations-Production | MDE-Production-Workstations | Wave1, Wave2 (workstations) |
| MDE-AV-Workstations-Pilot | Wave1, Wave2 (workstations) | none |
| MDE-AV-Servers-Production | MDE-Production-Servers | Wave1, Wave2 (servers) |
| MDE-AV-Servers-Pilot | Wave1, Wave2 (servers) | none |
| MDE-FW-CatchAll | All Devices + `Windows-Only` | the 6 groups |
| MDE-FW-Workstations | MDE-Production-Workstations | Wave1, Wave2 (workstations) |
| MDE-FW-Workstations-Pilot | Wave1, Wave2 (workstations) | none |
| MDE-FW-Rules-Workstations | MDE-Production-Workstations | Wave1, Wave2 (workstations) |
| MDE-FW-Rules-Workstations-Pilot | Wave1, Wave2 (workstations) | none |
| MDE-FW-Servers | MDE-Production-Servers | Wave1, Wave2 (servers) |
| MDE-FW-Servers-Pilot | Wave1, Wave2 (servers) | none |
| MDE-ASR-Audit-Plus-LSASS | All Devices + `Windows-Only` | none at first, then the groups moved to FullBlock |
| MDE-ASR-FullBlock | unassigned at first, then Wave1, Wave2 and production | none |

## Firewall: global configuration and rules

Intune separates the global configuration (`Microsoft Defender Firewall` profile) from the rules (`Microsoft Defender Firewall Rules` profile). A workstation therefore receives two firewall policies, one of each profile. These two profiles do not conflict ([Microsoft documentation](https://learn.microsoft.com/en-us/intune/intune-service/protect/endpoint-security-firewall-policy)).

Servers only receive the global configuration. Their rules depend on the role, the administration method and the network.

## Naming convention

```
MDE-<Category>-<Scope>[-<Sub-scope>]
```

Categories: `EDR`, `AV`, `FW`, `FW-Rules`, `ASR`. The `Pilot` suffix marks the version meant for Wave1 and Wave2.

## Next steps

- [03-policies-reference.md](03-policies-reference.md): settings of each policy
- [04-deployment-plan.md](04-deployment-plan.md): deployment calendar
