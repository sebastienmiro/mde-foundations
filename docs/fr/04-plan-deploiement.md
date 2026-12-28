# Plan de déploiement

Le déploiement s'étale sur onze semaines pour un parc de plusieurs centaines de postes. Les durées s'adaptent à la taille du parc et au volume d'événements observé.

## Calendrier

| Semaine | Étape |
|---|---|
| 1 | Groupes, filtre et policies de couverture |
| 2 | Antivirus et firewall : pilotes puis production |
| 3-6 | Analyse ASR en Audit |
| 7 | FullBlock sur Wave1 |
| 8-9 | FullBlock sur Wave2 |
| 10-11 | FullBlock en production |

## Semaine 1 : couverture

1. Créer les six groupes Entra ID (`scripts/01-create-groups.ps1`) et remplir les groupes Wave1.
2. Créer le filtre `Windows-Only`.
3. Créer et affecter `MDE-EDR-Onboarding`.
4. Créer et affecter `MDE-AV-CatchAll` et `MDE-FW-CatchAll`, avec exclusion des six groupes.
5. Créer et affecter `MDE-ASR-Audit-Plus-LSASS`.
6. Activer Tamper Protection au niveau tenant.

À vérifier : les groupes dynamiques contiennent les machines attendues, les appareils remontent dans le portail Defender et un appareil de test hors des six groupes reçoit les policies catch-all.

Les machines des six groupes ne reçoivent pas encore de policy antivirus ni firewall du socle. Les policies de la semaine 2 sont à préparer dès maintenant pour limiter cette période.

## Semaine 2 : antivirus et firewall

1. Affecter les policies pilotes à Wave1 : `MDE-AV-*-Pilot`, `MDE-FW-*-Pilot` et `MDE-FW-Rules-Workstations-Pilot`.
2. Observer 48 heures. Sur les postes, chercher les applications privées de flux entrants par `Allow Local Policy Merge = False` et ajouter les règles manquantes.
3. Remplir Wave2, observer à nouveau 48 heures.
4. Affecter les policies de production, avec exclusion des groupes Wave.

À vérifier : aucun appareil ne reçoit deux policies antivirus ou deux configurations globales de firewall.

## Semaines 3 à 6 : analyse ASR

`MDE-ASR-Audit-Plus-LSASS` collecte les événements sans bloquer, sauf pour la règle LSASS. Suivre `security.microsoft.com > Reports > Attack surface reduction rules` et cette requête :

```kql
DeviceEvents
| where Timestamp > ago(30d)
| where ActionType startswith "Asr"
| summarize Count = count() by ActionType, InitiatingProcessFileName, InitiatingProcessFolderPath
| order by Count desc
```

Pour chaque processus légitime et récurrent, ajouter une exclusion sous la règle concernée dans `MDE-ASR-FullBlock` et la consigner dans un registre :

| Règle ASR | Processus exclu | Justification | Demandeur | Date de revue |
|---|---|---|---|---|

La phase se termine quand aucun nouveau cas n'apparaît depuis une semaine. Sinon, la prolonger.

## Semaine 7 : FullBlock sur Wave1

1. Prévenir les utilisateurs concernés et ouvrir un canal d'incident.
2. Affecter `MDE-ASR-FullBlock` aux postes Wave1.
3. Exclure le même groupe de `MDE-ASR-Audit-Plus-LSASS`.
4. Observer 48 heures au minimum.

Les étapes 2 et 3 vont ensemble. Avec les deux policies sur un même appareil, les règles en conflit ne sont pas appliquées.

## Semaines 8 et 9 : FullBlock sur Wave2

Même opération pour les postes Wave2 et les serveurs Wave1, puis une semaine d'observation.

## Semaines 10 et 11 : FullBlock en production

1. Étendre aux serveurs Wave2, puis à `MDE-Production-Workstations` et `MDE-Production-Servers`.
2. Exclure les six groupes de `MDE-ASR-Audit-Plus-LSASS`, qui ne couvre plus que les orphelins.
3. Surveiller les blocages pendant deux semaines.

## Fin de cycle

Retirer les machines des groupes Wave. Elles passent sur les policies de production et les groupes sont prêts pour le cycle suivant.

## Retour arrière

Retirer le groupe de `MDE-ASR-FullBlock` et l'enlever des exclusions de `MDE-ASR-Audit-Plus-LSASS`. Les appareils repassent en Audit après synchronisation.

## Étapes suivantes

- [05-verification.md](05-verification.md) : vérifications
- [06-personnalisation.md](06-personnalisation.md) : adaptation au contexte
- [07-depannage.md](07-depannage.md) : dépannage
