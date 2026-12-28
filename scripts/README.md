# PowerShell deployment scripts

This directory contains the PowerShell scripts that deploy the MDE Foundations baseline via Microsoft Graph.

| Script | Purpose | Status |
|---|---|---|
| `00-install-prerequisites.ps1` | Installs the Microsoft Graph modules | Available |
| `01-create-groups.ps1` | Creates the six Entra ID groups | Available |
| `02` to `06` | Filter, EDR, antivirus, firewall and ASR policies, assignments | To be written |
| `99-verify-deployment.ps1` | Checks the tenant state | To be written |

Until the other scripts are available, create the policies by hand from the [policies reference](../docs/en/03-policies-reference.md).

## Prerequisites

- PowerShell 7.0 or higher (PowerShell 5.1 is not supported - some Graph SDK cmdlets behave differently)
- Internet access to install Microsoft Graph PowerShell modules
- An Entra ID account with one of the following roles:
  - Global Administrator (for initial deployment)
  - Intune Administrator + Security Administrator (combined)
- MDE tenant initialized
- MDE/Intune connection enabled (see [docs/en/01-prerequisites.md](../docs/en/01-prerequisites.md))

## Required Graph permissions

The scripts request the following delegated permissions on first connection:

- `Group.ReadWrite.All` - create and manage Entra ID groups
- `DeviceManagementConfiguration.ReadWrite.All` - create and manage Intune configuration policies
- `DeviceManagementServiceConfig.ReadWrite.All` - manage Intune service configuration
- `DeviceManagementApps.ReadWrite.All` - read application assignments
- `Policy.ReadWrite.ConditionalAccess` - referenced for consistency, not strictly required by these scripts
- `Directory.Read.All` - read directory information

Consent is requested interactively on first run.

## Usage

```powershell
.\00-install-prerequisites.ps1
.\01-create-groups.ps1 -WhatIf   # preview, no change applied
.\01-create-groups.ps1
```

`00-install-prerequisites.ps1` installs the modules for the current user and does not connect to any tenant. `01-create-groups.ps1` connects to Microsoft Graph if needed, including with `-WhatIf`, since it reads the existing groups.

### Naming convention

The dynamic rules use the `WRK-` and `SRV-` prefixes. Other prefixes are passed as parameters:

```powershell
.\01-create-groups.ps1 -WorkstationPrefix "LAP-" -ServerPrefix "SRV-"
```

### Existing groups

The script is idempotent: an existing group is not duplicated, and its dynamic rule is updated if it differs. It never deletes a group. The groups of the previous version (`MDE-CatchAll-Windows`, `MDE-Pilot-Workstations`, `MDE-Pilot-Servers`) are no longer used: remove them by hand once no policy targets them.

## Disconnection

After deployment, the Graph session can be terminated explicitly:

```powershell
Disconnect-MgGraph
```

This is not strictly necessary; the session expires automatically.

## Troubleshooting

If a script fails with an authentication error, verify:

- The Graph PowerShell modules are properly installed (`Get-Module Microsoft.Graph -ListAvailable`)
- The connection has been established with the correct scopes
- The account used has the required roles

For Graph-specific errors (HTTP 4xx, 5xx), the script displays the original error message. The most common errors:

| Error | Probable cause |
|---|---|
| `Insufficient privileges` | Missing role or scope not granted |
| `Resource not found` | Reference to an object that does not exist (e.g., a group not yet created) |
| `Conflicting object` | An object with the same name already exists in another scope |

For tenant-side problems (policies that do not apply on devices), see [docs/en/07-troubleshooting.md](../docs/en/07-troubleshooting.md).

## License

These scripts are provided under the MIT license, like the rest of the repository.
