# Deployment plan

Deployment spans eleven weeks for a fleet of several hundred workstations. Durations depend on fleet size and on the volume of events observed.

## Calendar

| Week | Step |
|---|---|
| 1 | Groups, filter and coverage policies |
| 2 | Antivirus and firewall: pilots, then production |
| 3-6 | ASR analysis in Audit |
| 7 | FullBlock on Wave1 |
| 8-9 | FullBlock on Wave2 |
| 10-11 | FullBlock in production |

## Week 1: coverage

1. Create the six Entra ID groups (`scripts/01-create-groups.ps1`) and fill the Wave1 groups.
2. Create the `Windows-Only` filter.
3. Create and assign `MDE-EDR-Onboarding`.
4. Create and assign `MDE-AV-CatchAll` and `MDE-FW-CatchAll`, excluding the six groups.
5. Create and assign `MDE-ASR-Audit-Plus-LSASS`.
6. Enable Tamper Protection at tenant level.

Check that dynamic groups contain the expected machines, that devices report in the Defender portal and that a test device outside the six groups receives the catch-all policies.

Machines in the six groups do not receive any baseline antivirus or firewall policy yet. Prepare the week 2 policies now to keep this period short.

## Week 2: antivirus and firewall

1. Assign the pilot policies to Wave1: `MDE-AV-*-Pilot`, `MDE-FW-*-Pilot` and `MDE-FW-Rules-Workstations-Pilot`.
2. Observe for 48 hours. On workstations, look for applications that lost inbound traffic because of `Allow Local Policy Merge = False` and add the missing rules.
3. Fill Wave2 and observe for another 48 hours.
4. Assign the production policies, excluding the Wave groups.

Check that no device receives two antivirus policies or two global firewall configurations.

## Weeks 3 to 6: ASR analysis

`MDE-ASR-Audit-Plus-LSASS` collects events without blocking, except for the LSASS rule. Follow `security.microsoft.com > Reports > Attack surface reduction rules` and this query:

```kql
DeviceEvents
| where Timestamp > ago(30d)
| where ActionType startswith "Asr"
| summarize Count = count() by ActionType, InitiatingProcessFileName, InitiatingProcessFolderPath
| order by Count desc
```

For each legitimate and recurring process, add an exclusion under the relevant rule in `MDE-ASR-FullBlock` and record it in a register:

| ASR rule | Excluded process | Justification | Requester | Review date |
|---|---|---|---|---|

The phase ends when no new case has appeared for a week. Otherwise, extend it.

## Week 7: FullBlock on Wave1

1. Notify the users concerned and open an incident channel.
2. Assign `MDE-ASR-FullBlock` to the Wave1 workstations.
3. Exclude the same group from `MDE-ASR-Audit-Plus-LSASS`.
4. Observe for at least 48 hours.

Steps 2 and 3 go together. With both policies on one device, the conflicting rules are not applied.

## Weeks 8 and 9: FullBlock on Wave2

Same operation for Wave2 workstations and Wave1 servers, followed by one week of observation.

## Weeks 10 and 11: FullBlock in production

1. Extend to Wave2 servers, then to `MDE-Production-Workstations` and `MDE-Production-Servers`.
2. Exclude the six groups from `MDE-ASR-Audit-Plus-LSASS`, which then only covers orphans.
3. Monitor blocks for two weeks.

## End of cycle

Remove machines from the Wave groups. They move to the production policies and the groups are ready for the next cycle.

## Rollback

Remove the group from `MDE-ASR-FullBlock` and from the exclusions of `MDE-ASR-Audit-Plus-LSASS`. Devices return to Audit after synchronization.

## Next steps

- [05-verification.md](05-verification.md): verification
- [06-customization.md](06-customization.md): adapting to a context
- [07-troubleshooting.md](07-troubleshooting.md): troubleshooting
