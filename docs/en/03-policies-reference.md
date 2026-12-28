# Policies reference

This document lists every setting of the 15 baseline policies. It is used for manual deployment and to validate scripts. Assignments are in the [assignment matrix](02-architecture.md#assignment-matrix).

## Overview

| Category | Policies | Count |
|---|---|---|
| EDR | MDE-EDR-Onboarding | 1 |
| Antivirus | CatchAll, Workstations-Production, Workstations-Pilot, Servers-Production, Servers-Pilot | 5 |
| Firewall, global configuration | CatchAll, Workstations, Workstations-Pilot, Servers, Servers-Pilot | 5 |
| Firewall, rules | Rules-Workstations, Rules-Workstations-Pilot | 2 |
| ASR | Audit-Plus-LSASS, FullBlock | 2 |

## MDE-EDR-Onboarding

Creation: `Endpoint security > Endpoint detection and response`, platform `Windows 10, Windows 11, and Windows Server`, profile `Endpoint detection and response`.

| Parameter | Value |
|---|---|
| Microsoft Defender for Endpoint client configuration package type | Auto from connector |
| Sample sharing | All |
| Telemetry Reporting Frequency | Expedite |

## Antivirus

Creation: `Endpoint security > Antivirus`, platform `Windows 10, Windows 11, and Windows Server`, profile `Microsoft Defender Antivirus`.

A device receives a single antivirus policy and inherits nothing. The common settings must be entered in full in each of the five policies.

### Settings common to all five policies

| Parameter | Value |
|---|---|
| Allow Realtime Monitoring | Allowed |
| Allow Behavior Monitoring | Allowed |
| Allow IOAV Protection | Allowed |
| Allow Script Scanning | Allowed |
| Allow On Access Protection | Allowed |
| Real Time Scan Direction | Monitor all files (bi-directional) |
| Allow Cloud Protection | Allowed |
| Cloud Block Level | High |
| Cloud Extended Timeout | 50 |
| Submit Samples Consent | Send safe samples automatically |
| Allow Archive Scanning | Allowed |
| Allow Email Scanning | Allowed |
| Allow Full Scan On Mapped Network Drives | Not Allowed |
| Allow Scanning Network Files | Not Allowed |
| Disable Catchup Quick Scan | Disabled |
| Disable Catchup Full Scan | Disabled |
| Tamper Protection | Enabled |
| Disable Local Admin Merge | Disabled |
| Days To Retain Cleaned Malware | 30 |
| Disable Auto Exclusions | Not Configured |

### MDE-AV-CatchAll

Common settings only.

### MDE-AV-Workstations-Production

Common settings, plus:

| Parameter | Value |
|---|---|
| Scan Parameter | Full scan |
| Schedule Scan Day | Saturday |
| Schedule Scan Time | 120 (02:00) |
| Schedule Quick Scan Time | 720 (12:00) |
| Avg CPU Load Factor | 25 |
| Disable CPU Throttle On Idle Scans | Disabled |
| Check For Signatures Before Running Scan | Enabled |
| Signature Update Interval | 4 |

### MDE-AV-Workstations-Pilot

Full copy of `MDE-AV-Workstations-Production`, with `Cloud Block Level` set to `High Plus`.

### MDE-AV-Servers-Production

Common settings, plus:

| Parameter | Value |
|---|---|
| Scan Parameter | Quick scan |
| Schedule Scan Day | Sunday |
| Schedule Quick Scan Time | 180 (03:00) |
| Avg CPU Load Factor | 10 |
| Disable CPU Throttle On Idle Scans | Disabled |

On Windows Server 2016 and later, automatic role exclusions apply as long as `Disable Auto Exclusions` is not `Enabled`.

### MDE-AV-Servers-Pilot

Full copy of `MDE-AV-Servers-Production`, with `Cloud Block Level` set to `High Plus`.

## Firewall, global configuration

Creation: `Endpoint security > Firewall`, platform `Windows 10, Windows 11, and Windows Server`, profile `Microsoft Defender Firewall`.

Values common to all five policies, for the three network profiles (Domain, Private, Public):

| Parameter | Value |
|---|---|
| Enable Firewall | True |
| Default Inbound Action | Block |
| Default Outbound Action | Allow |
| Disable Unicast Responses To Multicast Broadcast Traffic | False |
| Disable Stealth Mode | False |
| Disable Stealth Mode IPsec Secured Packet Exemption | False |
| Allow Local IPsec Policy Merge | False |

Values specific to each policy:

| Policy | Allow Local Policy Merge | Disable Inbound Notifications |
|---|---|---|
| MDE-FW-CatchAll | True | False |
| MDE-FW-Workstations | False | False |
| MDE-FW-Workstations-Pilot | False | False |
| MDE-FW-Servers | True | True |
| MDE-FW-Servers-Pilot | True | True |

> ⚠️ With `Allow Local Policy Merge` set to `False`, local rules are ignored, including those created by Windows roles and installers ([Microsoft documentation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules)). On a server this cuts inbound traffic, RDP and WinRM included, until the rules are pushed by Intune. On workstations, any application that expects inbound connections needs an Intune rule: validate on Wave1.

Firewall policies are not supported on domain controllers managed through Security Management for MDE.

## Firewall, workstation rules

Creation: `Endpoint security > Firewall`, platform `Windows 10, Windows 11, and Windows Server`, profile `Microsoft Defender Firewall Rules`.

`MDE-FW-Rules-Workstations` and `MDE-FW-Rules-Workstations-Pilot` contain the same rules.

| Rule | Direction | Action | Protocol | Ports | Remote addresses | Profiles |
|---|---|---|---|---|---|---|
| Block-Outbound-SMB-Internet | Outbound | Block | TCP | Remote 445 | Internet | Domain, Private, Public |
| Block-Outbound-Legacy-Protocols | Outbound | Block | TCP | Remote 21, 23, 69 | Any | Domain, Private, Public |
| Block-Inbound-RDP-Public | Inbound | Block | TCP | Local 3389 | Any | Public |
| Allow-Inbound-ICMPv4-Echo-Domain | Inbound | Allow | ICMPv4 | Type 8 (Echo Request) | Any | Domain |

## Attack Surface Reduction

Creation: `Endpoint security > Attack surface reduction`, platform `Windows 10, Windows 11, and Windows Server`, profile `Attack Surface Reduction Rules`.

| Rule | GUID | Audit-Plus-LSASS | FullBlock |
|---|---|---|---|
| Block credential stealing from LSASS | 9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2 | **Block** | Block |
| Block abuse of exploited vulnerable signed drivers | 56a863a9-875e-4185-98a7-b882c64b5ce5 | Audit | Block |
| Block persistence through WMI event subscription | e6db77e5-3df2-4cf1-b95a-636979351e5b | Audit | Block |
| Block execution of potentially obfuscated scripts | 5beb7efe-fd9a-4556-801d-275e5ffc04cc | Audit | Block |
| Block JavaScript or VBScript from launching downloaded executable content | d3e037e1-3eb8-44c8-a917-57927947596d | Audit | Block |
| Block executable content from email client and webmail | be9ba2d9-53ea-4cdc-84e5-9b1eeee46550 | Audit | Block |
| Block untrusted and unsigned processes that run from USB | b2b3f03d-6a65-4f7b-a9c7-1c7ef74a9ba4 | Audit | Block |
| Block executable files from running unless they meet a prevalence, age, or trusted list criterion | 01443614-cd74-433a-b99e-2ecdc07bfc25 | Audit | Block |
| Use advanced protection against ransomware | c1db55ab-c21a-4637-bb3f-a12568109d35 | Audit | Block |
| Block all Office applications from creating child processes | d4f940ab-401b-4efc-aadc-ad5f3c50688a | Audit | Block |
| Block Office applications from creating executable content | 3b576869-a4ec-4529-8536-b80a7769e899 | Audit | Block |
| Block Office applications from injecting code into other processes | 75668c1f-73b5-4cf0-bb93-3ecf5cb7cc84 | Audit | Block |
| Block Win32 API calls from Office macros | 92e97fa1-2edf-4476-bdd6-9dd0b4dddc7b | Audit | Block |
| Block Adobe Reader from creating child processes | 7674ba52-37eb-4a4f-a9a1-f0f9a1619a2c | Audit | Block |

`MDE-ASR-FullBlock` is created from the start, unassigned. It is rolled out in waves after telemetry analysis.

### Per-rule exclusions

Exclusions are entered in `MDE-ASR-FullBlock`, under each rule (*ASR Only Per Rule Exclusions*). This section only appears once the rule has a mode. An exclusion-only policy would therefore set a second mode for the same rule, and Intune does not apply a conflicting setting ([Microsoft documentation](https://learn.microsoft.com/en-us/intune/intune-service/protect/endpoint-security-asr-policy)).

### Specific cases

- The LSASS rule and the Office code injection rule do not support Warn mode.
- The WMI persistence rule is not supported through Intune on Windows Server 2012 R2 and 2016 with the unified solution.
- Not all rules generate EDR alerts. The [Microsoft reference](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference) states it for each one.

## Tenant-level configuration

In `security.microsoft.com > Settings > Endpoints > Advanced features`:

| Feature | State |
|---|---|
| Tamper Protection | On |
| Automated Investigation | On, Semi mode at first |
| Live Response for Servers | On (requires MDE P2) |
| Allow or block file | On |

## Points to validate

This baseline has not yet been validated end to end in a test tenant.

- `Avg CPU Load Factor`, `Signature Update Interval` and `Days To Retain Cleaned Malware` are proposed values, to confirm for each context.
- Setting names may vary slightly between versions of the Intune admin center.

## Next steps

- [04-deployment-plan.md](04-deployment-plan.md): deployment calendar
