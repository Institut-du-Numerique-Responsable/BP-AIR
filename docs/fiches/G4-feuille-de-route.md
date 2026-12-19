---
id: G4
titre: Construire et faire valider la feuille de route
description: >-
  Construire une feuille de route numérique responsable budgétée et planifiée, puis obtenir l'engagement formel qui en fait un projet d'entreprise.
theme: Gouvernance et stratégie
statut: brouillon
proprietaire: INR/ISIT
contributeurs: [Guillaume Gallon]
reviewers: []
version: 0.2
maj: 2026-12-19
fiches_liees: [G3, M1, I2, D1]
---

# G4 — Construire et faire valider la feuille de route

> **Public cible.** Architectes (maître d'œuvre), pilotes de chantiers, Achats, DAF, CODIR.

## Objectif

Transformer le diagnostic et les objectifs en un plan d'action budgété, daté et attribué, puis obtenir la décision qui l'inscrit au budget et au schéma directeur.

!!! tip "À retenir"
    Une direction finance un plan qui donne, pour chaque action, un gain, un coût,
    un pilote et une date. Gardez des objectifs stables sur trois ans et révisez les
    actions chaque année.

## Contexte et enjeux

La feuille de route relie le diagnostic ([M1](M1-diagnostic.md)) et les objectifs ([G3](G3-objectifs-odd.md)) à la mise en œuvre. Un comité de direction rejette un plan qui aligne des chantiers techniques sans dire ce que l'organisation y gagne. Il finance un plan qui présente, pour chaque action, un gain, un coût, un responsable et une date. Voir le [guide](../guide-unifie.md#23-pilier-2-urbanisation-et-architecture-en-couches).

Deux écueils se répondent. Un plan détaillé à trois ans devient faux en six mois. Un plan sans engagement au-delà de l'année interdit les chantiers de fond, comme un décommissionnement ou une migration. Une feuille de route tient quand elle fixe des objectifs stables sur plusieurs années et révise ses actions chaque année.

!!! warning "Point de vigilance"
    Une action sans pilote ou sans valeur de départ ne se suit pas. Vérifiez aussi
    la charge des équipes : un plan qui s'ajoute aux projets en cours ne démarre
    pas.

## Étapes de mise en œuvre

1. **Lister les actions candidates.** Partir des écarts du diagnostic et des objectifs retenus en G3. Couvrir toutes les couches : gouvernance, métier, applications, données, infrastructure. Exemples : décommissionner une application, prolonger la durée de vie d'un parc, nettoyer un entrepôt de données, ajouter des contrôles dans la chaîne d'intégration.

2. **Évaluer chaque action.** Estimer le gain attendu (environnemental, financier, conformité, risque évité), le coût, la durée, les dépendances et le risque. Écrire l'hypothèse derrière chaque estimation.

3. **Prioriser en atelier.** Placer les actions sur une matrice impact et effort avec les métiers, les achats et l'exploitation. Retenir d'abord quelques actions à fort impact et faible effort : elles financent la suite et lui donnent du crédit.

4. **Rédiger une fiche par action.** Y inscrire le pilote, l'objectif mesurable, l'indicateur et sa valeur de départ, le budget, les jalons et les dépendances.

5. **Ordonner dans le temps.** Répartir les actions sur trois ans : la première année par trimestre, les deux suivantes par semestre. Vérifier que la charge reste compatible avec les projets déjà engagés.

6. **Inscrire le plan dans les circuits existants.** Intégrer les actions au schéma directeur et au budget annuel. Rédiger la politique d'achats numériques responsables avec les Achats ([I2](I2-achats-responsables.md)).

7. **Faire décider.** Présenter à la direction une synthèse de deux pages qui traduit les gains en langage financier : énergie, licences, matériel, dette technique, risque réglementaire. Demander le vote du budget de la première année.

8. **Réviser chaque année.** Comparer les résultats aux objectifs avec le tableau de bord ([M2](M2-pilotage-kpi.md)), retirer les actions sans effet, ajouter celles que le terrain fait remonter.

## Livrables attendus

- une liste d'actions évaluées et classées ;
- une fiche par action retenue, avec son pilote et son indicateur ;
- un calendrier sur trois ans ;
- un budget de première année, inscrit au budget annuel ;
- une synthèse pour la direction ;
- une politique d'achats numériques responsables.

## Indicateurs et objectifs

- **KPI** : part des actions dotées d'un pilote, d'un budget et d'un indicateur ; part des jalons tenus à la date prévue ; part du budget voté engagée ; politique d'achats rédigée (oui ou non).
- ***OKR*** : la direction valide la feuille de route sur trois ans et inscrit le budget de la première année ; chaque action retenue a un pilote avant le lancement.

## Pièges à éviter

- Présenter un plan technique sans lien avec la valeur pour les métiers. Le comité de direction le rejette.
- Figer le plan. Garder des objectifs stables et réviser les actions chaque année.
- Laisser une action sans pilote ou sans valeur de départ.
- Oublier de traduire les gains techniques en euros et en risques.
- Empiler les actions sans vérifier la charge des équipes.

## Outils et ressources

*🟢 = outil open source ; les outils sans pastille ne le sont pas (ou partiellement).*

> Cette sélection ne retient que les outils mobilisables sur ce chantier. Le catalogue complet de l'INR (355 ressources classées en 15 thèmes, liens vérifiés) tient la référence à jour : [**Boîte à outils du Numérique Responsable**](https://sustainableit-tools.isit-europe.org/).

| Outil / Ressource | Usage | Lien |
|---|---|---|
| 🟢 Clausier NR (INR) | Clauses CCTP/CCAP | <https://institutnr.org/clausier-numerique-ecoresponsable> |

## Fiches liées

- [G3 — Identifier et prioriser les objectifs](G3-objectifs-odd.md)
- [M1 — Faire l'état des lieux](M1-diagnostic.md)
- [I2 — Achats numériques responsables](I2-achats-responsables.md)
- [D1 — Mettre en œuvre et contrôler la conformité](D1-conformite.md)

<!-- Notes de coédition (interne au GT, non publiées sur le site) :
     Fiche étoffée le 2026-12-19 : étapes détaillées, livrables, objections,
     objectifs rapportés à une valeur de départ. Ajouts à relire et à valider
     par le GT. -->
