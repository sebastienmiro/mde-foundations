# Référence des policies

Ce document liste tous les paramètres des 15 policies du socle. Il sert au déploiement manuel et à la validation des scripts. Les affectations figurent dans la [matrice d'affectation](02-architecture.md#matrice-daffectation).

## Vue d'ensemble

| Catégorie | Policies | Nombre |
|---|---|---|
| EDR | MDE-EDR-Onboarding | 1 |
| Antivirus | CatchAll, Workstations-Production, Workstations-Pilot, Servers-Production, Servers-Pilot | 5 |
| Firewall, configuration globale | CatchAll, Workstations, Workstations-Pilot, Servers, Servers-Pilot | 5 |
| Firewall, règles | Rules-Workstations, Rules-Workstations-Pilot | 2 |
| ASR | Audit-Plus-LSASS, FullBlock | 2 |

## MDE-EDR-Onboarding

Création : `Endpoint security > Endpoint detection and response`, plateforme `Windows 10, Windows 11, and Windows Server`, profil `Endpoint detection and response`.

| Paramètre | Valeur |
|---|---|
| Microsoft Defender for Endpoint client configuration package type | Auto from connector |
| Sample sharing | All |
| Telemetry Reporting Frequency | Expedite |

## Antivirus

Création : `Endpoint security > Antivirus`, plateforme `Windows 10, Windows 11, and Windows Server`, profil `Microsoft Defender Antivirus`.

Un appareil ne reçoit qu'une seule policy antivirus et n'hérite de rien. Le socle commun doit être saisi en entier dans chacune des cinq policies.

### Socle commun aux cinq policies

| Paramètre | Valeur |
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

Socle commun, sans autre paramètre.

### MDE-AV-Workstations-Production

Socle commun, plus :

| Paramètre | Valeur |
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

Copie complète de `MDE-AV-Workstations-Production`, avec `Cloud Block Level` à `High Plus`.

### MDE-AV-Servers-Production

Socle commun, plus :

| Paramètre | Valeur |
|---|---|
| Scan Parameter | Quick scan |
| Schedule Scan Day | Sunday |
| Schedule Quick Scan Time | 180 (03:00) |
| Avg CPU Load Factor | 10 |
| Disable CPU Throttle On Idle Scans | Disabled |

Sur Windows Server 2016 et versions ultérieures, les exclusions automatiques liées aux rôles s'appliquent tant que `Disable Auto Exclusions` n'est pas à `Enabled`.

### MDE-AV-Servers-Pilot

Copie complète de `MDE-AV-Servers-Production`, avec `Cloud Block Level` à `High Plus`.

## Firewall, configuration globale

Création : `Endpoint security > Firewall`, plateforme `Windows 10, Windows 11, and Windows Server`, profil `Microsoft Defender Firewall`.

Valeurs communes aux cinq policies, pour les trois profils réseau (Domain, Private, Public) :

| Paramètre | Valeur |
|---|---|
| Enable Firewall | True |
| Default Inbound Action | Block |
| Default Outbound Action | Allow |
| Disable Unicast Responses To Multicast Broadcast Traffic | False |
| Disable Stealth Mode | False |
| Disable Stealth Mode IPsec Secured Packet Exemption | False |
| Allow Local IPsec Policy Merge | False |

Valeurs propres à chaque policy :

| Policy | Allow Local Policy Merge | Disable Inbound Notifications |
|---|---|---|
| MDE-FW-CatchAll | True | False |
| MDE-FW-Workstations | False | False |
| MDE-FW-Workstations-Pilot | False | False |
| MDE-FW-Servers | True | True |
| MDE-FW-Servers-Pilot | True | True |

> ⚠️ Avec `Allow Local Policy Merge` à `False`, les règles locales sont ignorées, y compris celles des rôles Windows et des installeurs ([documentation Microsoft](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules)). Sur un serveur, cela coupe les flux entrants, RDP et WinRM compris, tant que les règles n'ont pas été poussées par Intune. Sur les postes, toute application qui attend des connexions entrantes a besoin d'une règle Intune : à valider sur Wave1.

Les policies firewall ne sont pas prises en charge sur les contrôleurs de domaine gérés par Security Management for MDE.

## Firewall, règles des postes

Création : `Endpoint security > Firewall`, plateforme `Windows 10, Windows 11, and Windows Server`, profil `Microsoft Defender Firewall Rules`.

`MDE-FW-Rules-Workstations` et `MDE-FW-Rules-Workstations-Pilot` contiennent les mêmes règles.

| Règle | Direction | Action | Protocole | Ports | Adresses distantes | Profils |
|---|---|---|---|---|---|---|
| Block-Outbound-SMB-Internet | Outbound | Block | TCP | Remote 445 | Internet | Domain, Private, Public |
| Block-Outbound-Legacy-Protocols | Outbound | Block | TCP | Remote 21, 23, 69 | Any | Domain, Private, Public |
| Block-Inbound-RDP-Public | Inbound | Block | TCP | Local 3389 | Any | Public |
| Allow-Inbound-ICMPv4-Echo-Domain | Inbound | Allow | ICMPv4 | Type 8 (Echo Request) | Any | Domain |

## Attack Surface Reduction

Création : `Endpoint security > Attack surface reduction`, plateforme `Windows 10, Windows 11, and Windows Server`, profil `Attack Surface Reduction Rules`.

| Règle | GUID | Audit-Plus-LSASS | FullBlock |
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

`MDE-ASR-FullBlock` est créée dès le départ, sans affectation. Elle est déployée par vagues après l'analyse de la télémétrie.

### Exclusions par règle

Les exclusions se saisissent dans `MDE-ASR-FullBlock`, sous chaque règle (*ASR Only Per Rule Exclusions*). Cette section n'apparaît que si la règle a un mode. Une policy réservée aux exclusions définirait donc un second mode pour la même règle, et Intune n'applique pas un réglage en conflit ([documentation Microsoft](https://learn.microsoft.com/en-us/intune/intune-service/protect/endpoint-security-asr-policy)).

### Particularités

- Les règles sur LSASS et sur l'injection de code par Office ne prennent pas en charge le mode Warn.
- La règle sur la persistance WMI n'est pas prise en charge par Intune sur Windows Server 2012 R2 et 2016 avec la solution unifiée.
- Les règles ne génèrent pas toutes des alertes EDR. La [référence Microsoft](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference) le précise pour chacune.

## Configuration au niveau tenant

Dans `security.microsoft.com > Settings > Endpoints > Advanced features` :

| Fonction | État |
|---|---|
| Tamper Protection | On |
| Automated Investigation | On, mode Semi au départ |
| Live Response for Servers | On (MDE P2 requis) |
| Allow or block file | On |

## Points à valider

Ce socle n'a pas encore été validé de bout en bout dans un tenant de test.

- `Avg CPU Load Factor`, `Signature Update Interval` et `Days To Retain Cleaned Malware` sont des valeurs proposées, à confirmer selon le contexte.
- Les noms de paramètres peuvent varier légèrement selon la version du centre d'administration Intune.

## Étapes suivantes

- [04-plan-deploiement.md](04-plan-deploiement.md) : calendrier de déploiement
