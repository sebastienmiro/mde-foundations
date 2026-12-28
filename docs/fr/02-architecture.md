# Architecture

Ce document décrit les choix structurels du socle MDE Foundations : groupes, ciblage et types de policies. Il suit le modèle de la [série du blog](https://blog.sebastienmiro.fr/series/mde-foundations/).

## Principes de conception

**Un appareil, une policy par profil.** Pour l'antivirus, la configuration globale du firewall et l'ASR, un appareil reçoit une seule policy. Il n'y a pas de socle commun à empiler.

**Des policies autosuffisantes.** Chaque policy contient toute la configuration de son périmètre. Désaffecter une policy ne retire rien aux autres.

**Une couverture des orphelins.** Un appareil Windows hors des groupes prévus reçoit les policies catch-all.

**Une séparation des postes et des serveurs.** Leurs contraintes diffèrent, leurs policies sont distinctes dès le départ.

## Groupes Entra ID

| Groupe | Type | Contenu |
|---|---|---|
| MDE-Pilot-Workstations-Wave1 | Statique | Environ 10 % des postes, profils variés |
| MDE-Pilot-Workstations-Wave2 | Statique | Environ 30 % supplémentaires, après validation de Wave1 |
| MDE-Production-Workstations | Dynamique | Tous les postes (préfixe `WRK-`) |
| MDE-Pilot-Servers-Wave1 | Statique | 2 à 5 serveurs non critiques |
| MDE-Pilot-Servers-Wave2 | Statique | Quelques serveurs de plus, rôles variés |
| MDE-Production-Servers | Dynamique | Tous les serveurs (préfixe `SRV-`) |

Un appareil pilote reste membre du groupe de production. Ce sont les exclusions d'affectation qui lui évitent de recevoir les deux policies. Les groupes Wave sont vidés à la fin de chaque cycle de déploiement.

Règle dynamique des postes :

```
(device.deviceOSType -eq "Windows") and (device.displayName -startsWith "WRK-")
```

Règle dynamique des serveurs :

```
(device.deviceOSType -startsWith "Windows") and (device.displayName -startsWith "SRV-")
```

Les serveurs gérés par Security Management for MDE ont pour valeur `Windows Server` dans `deviceOSType`. Une règle `-eq "Windows"` les laisserait hors du groupe.

## Filtre d'affectation Windows-Only

`All Devices` contient aussi les appareils iOS, Android et macOS. Le filtre `Windows-Only` limite les policies aux appareils Windows. Il se crée dans `intune.microsoft.com > Appareils > Filtres`, plateforme `Windows 10 et plus tard` :

```
(device.deviceTrustType -ne "Azure AD registered")
```

La plateforme limite déjà le filtre à Windows. La règle écarte en plus les appareils personnels simplement enregistrés dans Entra ID.

Les filtres d'affectation ne sont pas pris en charge sur les appareils gérés par Security Management for MDE, qui les ignorent ([documentation Microsoft](https://learn.microsoft.com/en-us/intune/intune-service/protect/mde-security-integration)). La documentation ne précise pas non plus si `All Devices` contient ces appareils. Avant de compter sur le catch-all pour un serveur orphelin, le vérifier sur un serveur de test placé hors des six groupes. S'il ne reçoit pas la policy, l'ajouter à un groupe serveurs.

## Types de policies

| Type | Cible | Policies |
|---|---|---|
| Universelle | All Devices + `Windows-Only` | MDE-EDR-Onboarding, MDE-ASR-Audit-Plus-LSASS (au départ) |
| Catch-all | All Devices + `Windows-Only`, exclusion des 6 groupes | MDE-AV-CatchAll, MDE-FW-CatchAll |
| Spécifique | Un périmètre, pilotes exclus de la production | Toutes les autres |

```mermaid
flowchart TD
    A[Appareil Windows] --> B{Poste Wave1 ou Wave2 ?}
    B -->|Oui| C[Policies postes pilotes]
    B -->|Non| D{Production postes ?}
    D -->|Oui| E[Policies postes production]
    D -->|Non| F{Serveur Wave1 ou Wave2 ?}
    F -->|Oui| H[Policies serveurs pilotes]
    F -->|Non| I{Production serveurs ?}
    I -->|Oui| J[Policies serveurs production]
    I -->|Non| K[Orphelin : policies catch-all]

    style C fill:#ffe8cc
    style E fill:#d4f4d4
    style H fill:#ffe8cc
    style J fill:#d4f4d4
    style K fill:#fff4cc
```

## Matrice d'affectation

| Policy | Include | Exclude |
|---|---|---|
| MDE-EDR-Onboarding | All Devices + `Windows-Only` | aucune |
| MDE-AV-CatchAll | All Devices + `Windows-Only` | les 6 groupes |
| MDE-AV-Workstations-Production | MDE-Production-Workstations | Wave1, Wave2 (postes) |
| MDE-AV-Workstations-Pilot | Wave1, Wave2 (postes) | aucune |
| MDE-AV-Servers-Production | MDE-Production-Servers | Wave1, Wave2 (serveurs) |
| MDE-AV-Servers-Pilot | Wave1, Wave2 (serveurs) | aucune |
| MDE-FW-CatchAll | All Devices + `Windows-Only` | les 6 groupes |
| MDE-FW-Workstations | MDE-Production-Workstations | Wave1, Wave2 (postes) |
| MDE-FW-Workstations-Pilot | Wave1, Wave2 (postes) | aucune |
| MDE-FW-Rules-Workstations | MDE-Production-Workstations | Wave1, Wave2 (postes) |
| MDE-FW-Rules-Workstations-Pilot | Wave1, Wave2 (postes) | aucune |
| MDE-FW-Servers | MDE-Production-Servers | Wave1, Wave2 (serveurs) |
| MDE-FW-Servers-Pilot | Wave1, Wave2 (serveurs) | aucune |
| MDE-ASR-Audit-Plus-LSASS | All Devices + `Windows-Only` | aucune au départ, puis les groupes passés en FullBlock |
| MDE-ASR-FullBlock | non affectée au départ, puis Wave1, Wave2 et production | aucune |

## Firewall : configuration globale et règles

Intune sépare la configuration globale (profil `Pare-feu Microsoft Defender`) et les règles (profil `Règles de pare-feu Microsoft Defender`). Un poste reçoit donc deux policies firewall, une de chaque profil. Ces deux profils n'entrent pas en conflit ([documentation Microsoft](https://learn.microsoft.com/en-us/intune/intune-service/protect/endpoint-security-firewall-policy)).

Les serveurs ne reçoivent que la configuration globale. Leurs règles dépendent du rôle, du mode d'administration et du réseau.

## Convention de nommage

```
MDE-<Catégorie>-<Périmètre>[-<Sous-périmètre>]
```

Catégories : `EDR`, `AV`, `FW`, `FW-Rules`, `ASR`. Le suffixe `Pilot` désigne la version destinée à Wave1 et Wave2.

## Étapes suivantes

- [03-reference-policies.md](03-reference-policies.md) : paramètres de chaque policy
- [04-plan-deploiement.md](04-plan-deploiement.md) : calendrier de déploiement
