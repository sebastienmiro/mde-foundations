# MDE Foundations

> 🇬🇧 [English version](README.md)

Un socle communautaire pour déployer Microsoft Defender for Endpoint via Microsoft Intune, couvrant les postes de travail et serveurs Windows, avec une approche structurée par groupes et une stratégie de déploiement progressive.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Blog](https://img.shields.io/badge/Lire%20le%20blog-blog.sebastienmiro.fr-blue)](https://blog.sebastienmiro.fr)

> ⚠️ **Important** - Ce socle est un point de départ. Il a été conçu à partir des constats récurrents en audit et des recommandations Microsoft, mais il ne convient pas tel quel à tous les contextes. Chaque policy doit être revue par rapport aux exigences métier avant déploiement.

## Pourquoi ce projet

Les configurations MDE rencontrées en audit sont rarement cohérentes. Les problèmes fréquents :

- Tamper Protection désactivée
- Règles ASR figées en mode Audit indéfiniment
- Exclusions antivirus héritées de produits antérieurs, jamais réévaluées
- Scripts d'onboarding déployés via GPO sans inventaire fiable
- Méthodes de gestion mixtes (Intune + GPO + scripts locaux) sans source de vérité claire
- Aucune distinction entre postes de travail et serveurs dans le ciblage

Ce projet fournit un socle qui adresse ces problèmes, avec une séparation claire entre socle minimal catch-all, policies de production et policies pilote, pour les postes de travail et les serveurs.

## Contenu du socle

Chaque appareil reçoit une seule policy par profil. Les policies sont autosuffisantes et ne se superposent pas.

- Six groupes Entra ID : Wave1, Wave2 et production, pour les postes et pour les serveurs
- Un filtre d'affectation `Windows-Only`
- Une policy d'onboarding EDR
- Cinq policies antivirus : catch-all, postes, postes pilotes, serveurs, serveurs pilotes
- Sept policies firewall : cinq configurations globales et deux jeux de règles pour les postes
- Deux policies ASR : `MDE-ASR-Audit-Plus-LSASS` au départ, puis `MDE-ASR-FullBlock` par vagues
- Au niveau tenant : Tamper Protection, Security Management for MDE, investigation automatisée en mode Semi

## État du projet

| Élément | État |
|---|---|
| Documentation française et anglaise | Disponible |
| Scripts `00` (prérequis) et `01` (groupes) | Disponibles |
| Scripts `02` à `06` et `99` (policies, affectations, vérification) | À écrire |
| Validation de bout en bout dans un tenant de test | À faire |
| Exports IntuneManagement | Prévus après validation |

## Méthode de déploiement

Les groupes se créent par script, les policies à la main dans le centre d'administration Intune.

```powershell
cd scripts
.\00-install-prerequisites.ps1
.\01-create-groups.ps1 -WhatIf   # aperçu
.\01-create-groups.ps1
```

Les policies se créent ensuite à partir de la [référence](docs/fr/03-reference-policies.md), dans l'ordre du [plan de déploiement](docs/fr/04-plan-deploiement.md). Voir aussi [scripts/README.md](scripts/README.md).

## Documentation

| Document | Sujet |
|---|---|
| [01-prerequis.md](docs/fr/01-prerequis.md) | Licences, activation du tenant, connexion MDE/Intune |
| [02-architecture.md](docs/fr/02-architecture.md) | Groupes, ciblage et matrice d'affectation |
| [03-reference-policies.md](docs/fr/03-reference-policies.md) | Référence exhaustive de chaque paramètre |
| [04-plan-deploiement.md](docs/fr/04-plan-deploiement.md) | Calendrier de déploiement progressif sur 11 semaines |
| [05-verification.md](docs/fr/05-verification.md) | Commandes PowerShell et vérifications dans le portail |
| [06-personnalisation.md](docs/fr/06-personnalisation.md) | Adapter le socle à son contexte |
| [07-depannage.md](docs/fr/07-depannage.md) | Problèmes courants et résolutions |

## Démarrage rapide

1. Vérifier que les [prérequis](docs/fr/01-prerequis.md) sont en place
2. Cloner ce dépôt
3. Créer les groupes avec les scripts, puis les policies à partir de la référence
4. Suivre le [plan de déploiement](docs/fr/04-plan-deploiement.md)
5. Valider avec le [guide de vérification](docs/fr/05-verification.md)

## Série de blog associée

Ce socle est accompagné d'une série technique en 11 épisodes sur [blog.sebastienmiro.fr](https://blog.sebastienmiro.fr/series/mde-foundations/), qui explique la logique derrière chaque policy et chaque paramètre.

| Épisode | Sujet |
|---|---|
| 1 | État des lieux des configurations courantes |
| 2 | Licences et onboarding des postes |
| 3 | Licences et onboarding des serveurs |
| 4 | Stratégie catch-all et ciblage des policies |
| 5 | Configuration antivirus |
| 6 | Firewall sur les trois profils réseau |
| 7 | Comprendre les règles ASR |
| 8 | Déploiement progressif des règles ASR |
| 9 | Tamper Protection et verrouillage de la configuration |
| 10 | Investigation et réponse avec MDE |
| 11 | Le template MDE Foundations |

## Contributions

Les issues et pull requests sont les bienvenues. L'identification de paramètres manquants, de valeurs incorrectes ou de meilleures approches est encouragée via l'ouverture d'une issue.

Les contributions particulièrement utiles :

- Validation en environnement réel (sandbox ou retour de production)
- Cas particuliers serveurs (contrôleurs de domaine, Exchange, SQL Server)
- Exports IntuneManagement (une fois la validation initiale terminée)
- Traductions et améliorations de la documentation

## Avertissement

Ce socle est fourni en l'état. Aucune responsabilité n'est assumée pour son utilisation en production. Toujours revoir et tester en environnement contrôlé avant déploiement.

## Licence

[MIT](LICENSE)

## Auteur

Sébastien Miro - [blog.sebastienmiro.fr](https://blog.sebastienmiro.fr)

CISSP, spécialisé en sécurité cloud Microsoft.
