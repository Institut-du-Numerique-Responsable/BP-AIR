---
id: C1
titre: Éco-concevoir les services numériques
description: >-
  Éco-concevoir les services numériques : intégrer la sobriété dès la conception et la maintenir dans le temps (RGESN, GR491, EcoIndex).
theme: Conception sobre
statut: brouillon
proprietaire: INR/ISIT
contributeurs: [Guillaume Gallon]
reviewers: []
version: 0.2
maj: 2026-12-19
fiches_liees: [C2, M1, D1]
---

# C1 — Éco-concevoir les services numériques

> **Public cible.** Développeurs, responsables de produit, architectes, spécialistes UX et équipes qualité.

## Objectif

Intégrer la sobriété dès le cadrage d'un service, la vérifier à chaque livraison et la maintenir pendant toute sa vie.

!!! tip "À retenir"
    Le premier gain vient des fonctionnalités que vous décidez de ne pas développer.
    Fixez ensuite un budget environnemental au cadrage, et vérifiez-le à chaque
    livraison.

## Contexte et enjeux

De nombreuses fonctionnalités sont peu ou jamais utilisées. Plutôt que de reprendre un pourcentage générique, mesurez leur usage réel. Le premier gain vient des fonctionnalités que vous décidez de ne pas développer. Intégrée dès le cadrage, l'écoconception réduit ensuite le poids des pages, le nombre de requêtes et la dette technique. Voir le [guide](../guide-unifie.md#26-pilier-5-architecture-logicielle-sobre-eco-conception).

L'interface ne représente qu'une partie du service. Les traitements côté serveur, les requêtes et le stockage pèsent aussi, et un audit limité à la page les ignore. Deux référentiels fournissent les critères : le **RGESN**, d'application volontaire ([D1](D1-conformite.md)), et le **GR491** de l'INR.

!!! warning "Point de vigilance"
    Un audit limité à la page ignore les traitements côté serveur, les requêtes et
    le stockage. Le RGESN reste d'application volontaire ([D1](D1-conformite.md)) :
    ne le présentez pas comme une obligation légale.

## Étapes de mise en œuvre

1. **Questionner le besoin.** Appliquer la **règle des 3U** avant le cadrage : la fonctionnalité est-elle utile, utilisée, utilisable ? Chercher d'abord si un service existant délivre la même valeur.

2. **Fixer un budget environnemental.** Écrire au cadrage les limites du service : poids maximal d'une page, nombre de requêtes, score EcoIndex visé, terminaux et débits pris en charge. Viser un terminal ancien et un réseau faible : le service reste alors utilisable sur du matériel dont vous prolongez la vie.

3. **Choisir une architecture sobre.** Privilégier les **standards ouverts** (REST, JSON, ODF, CSV), limiter les dépendances, paginer les listes, mettre en cache ce qui change peu et dimensionner les traitements côté serveur au besoin réel.

4. **Concevoir des parcours courts.** Réduire le nombre d'écrans par tâche, compresser les médias, charger les contenus à la demande. Mesurer avec EcoIndex, YellowLab et RequestMap.

5. **Automatiser les contrôles.** Brancher dans la chaîne d'intégration l'analyse statique (Creedengo, ex-EcoCode), la mesure EcoIndex, les tests de performance et l'audit automatisé d'accessibilité. Faire échouer la livraison quand le service dépasse son budget.

6. **Inscrire les critères dans la définition de « terminé ».** Une fonctionnalité est achevée quand elle respecte le budget et les critères d'accessibilité. Tenir des **revues d'architecture et de code** qui les vérifient.

7. **Exploiter sobrement.** Activer l'**ajustement automatique des ressources**, choisir un hébergeur engagé et garder la **rétrocompatibilité** avec les terminaux et navigateurs anciens.

8. **Suivre et retirer.** Mesurer l'usage réel après la mise en service. Supprimer les fonctionnalités inutilisées et décommissionner le service en fin de vie, données comprises ([C2](C2-cycle-vie-donnees.md)).

## Livrables attendus

- un budget environnemental par service ;
- un rapport d'audit initial selon le RGESN ou le GR491 ;
- des contrôles automatisés dans la chaîne d'intégration ;
- une définition de « terminé » qui inclut les critères NR ;
- une déclaration d'écoconception publiée, pour les services audités selon le RGESN.

## Indicateurs et objectifs

- **KPI** : score EcoIndex et poids moyen des pages ; nombre de requêtes par page ; taux d'usage réel des fonctionnalités (3U) ; part des services dotés d'un budget environnemental ; part des livraisons qui respectent ce budget.
- ***OKR*** : contrôles d'écoconception automatisés dans la chaîne d'intégration des 3 services principaux ; poids moyen des pages réduit par rapport à la mesure initiale, avec une cible fixée après le diagnostic ([M1](M1-diagnostic.md)). L'objectif de conformité RGAA figure en [C5](C5-accessibilite.md).

## Pièges à éviter

- Traiter l'éco-conception en fin de projet. Elle coûte alors plus cher et reste superficielle.
- Optimiser l'interface en ignorant les traitements côté serveur et les requêtes.
- Laisser la dette s'accumuler. Un service éco-conçu se dégrade au fil des maintenances sans contrôle automatisé.
- Ajouter une fonctionnalité sans avoir mesuré l'usage des précédentes.
- Tester sur le seul matériel récent des équipes.

## Outils et ressources

*🟢 = outil open source ; les outils sans pastille ne le sont pas (ou partiellement).*

> Cette sélection ne retient que les outils mobilisables sur ce chantier. Le catalogue complet de l'INR (355 ressources classées en 15 thèmes, liens vérifiés) tient la référence à jour : [**Boîte à outils du Numérique Responsable**](https://sustainableit-tools.isit-europe.org/).

| Outil / Ressource | Usage | Lien |
|---|---|---|
| 🟢 EcoIndex CLI | Poids des pages, CI/CD | <https://github.com/cnumr/EcoIndex_python> |
| 🟢 YellowLab Tools | Requêtes, perfs front | <https://yellowlab.tools/> |
| RequestMap | Cartographie des requêtes | <https://requestmap.webperf.tools/> |
| 🟢 Creedengo (ex-EcoCode) | Analyse statique du code avec SonarQube, CI/CD | <https://github.com/green-code-initiative/creedengo-rules-specifications> |
| 🟢 GR491 (INR) | Référentiel d'éco-conception | <https://gr491.isit-europe.org/> |
| RGESN | Référentiel général d'éco-conception | <https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/> |
| 🟢 Green Claude (INR) | Audit d'éco-conception et sobriété IA directement dans Claude Code | [Présentation](https://institut-du-numerique-responsable.github.io/green-claude/) · [dépôt](https://github.com/Institut-du-Numerique-Responsable/green-claude) |
| 🟢 Green Skill (INR) | Règles RGESN/GR491/Opquast/RGAA pour 11 assistants IA de code (Copilot, Cursor, Continue, Gemini CLI…) | [Présentation](https://institut-du-numerique-responsable.github.io/green-skill/) · [dépôt](https://github.com/Institut-du-Numerique-Responsable/green-skill) |

## Fiches liées

- [C2 — Maîtriser le cycle de vie des données](C2-cycle-vie-donnees.md)
- [M1 — Faire l'état des lieux](M1-diagnostic.md)
- [D1 — Mettre en œuvre et contrôler la conformité](D1-conformite.md)

<!-- Notes de coédition (interne au GT, non publiées sur le site) :
     Fiche étoffée le 2026-12-19 : étapes détaillées, livrables, objections,
     objectifs rapportés à une valeur de départ. Ajouts à relire et à valider
     par le GT. -->
