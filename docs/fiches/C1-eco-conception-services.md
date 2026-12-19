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
version: 0.1
maj: 2026-12-19
fiches_liees: [C2, M1, D1]
---

# C1 — Éco-concevoir les services numériques

> **Public cible.** Développeurs, responsables de produit, architectes, spécialistes UX et équipes qualité.

## Objectif

Intégrer la sobriété **dès la conception** des services, et la maintenir dans le temps.

## Contexte et enjeux

De nombreuses fonctionnalités sont peu ou jamais utilisées. Plutôt que de reprendre un pourcentage générique, mesurez leur usage réel. Intégrée dès le cadrage, l'écoconception réduit le poids des pages, le nombre de requêtes et la dette technique. Voir le [guide](../guide-unifie.md#26-pilier-5-architecture-logicielle-sobre-eco-conception).

## Étapes de mise en œuvre

1. Appliquer la **règle des 3U** dès la conception métier (Utile, Utilisé, Utilisable).
2. Privilégier les **standards ouverts** (REST, JSON, ODF, CSV).
3. Maîtriser **poids des pages, nombre de requêtes, poids des médias** (EcoIndex, YellowLab, RequestMap).
4. **Automatiser** les contrôles en CI/CD (analyse statique avec EcoCode, tests de performance, audit automatisé de l'accessibilité) et intégrer des critères NR dans les **critères d'achèvement de chaque fonctionnalité**.
5. Assurer la **rétrocompatibilité** et l'**ajustement automatique des ressources** ; choisir des hébergeurs engagés.
6. Mettre en place des **revues d'architecture et de code** spécifiques NR.

## Indicateurs et objectifs

- **KPI** : score EcoIndex / poids moyen des pages ; taux d'applications conformes RGAA (niveau AA) ; taux d'usage réel des fonctionnalités (3U).
- ***OKR*** : contrôles d'écoconception automatisés dans la chaîne d'intégration des 3 services principaux ; poids moyen des pages réduit par rapport à la mesure initiale, avec une cible fixée après le diagnostic ([M1](M1-diagnostic.md)). L'objectif de conformité RGAA figure en [C5](C5-accessibilite.md).

## Pièges à éviter

- Éco-conception « en fin de projet » → coûteuse et superficielle.
- Optimiser l'interface en ignorant les traitements côté serveur et les requêtes.
- Laisser la dette s'accumuler : un service éco-conçu se dégrade au fil des maintenances non outillées.

## Outils et ressources

*🟢 = outil open source ; les outils sans pastille ne le sont pas (ou partiellement).*

> Cette sélection ne retient que les outils mobilisables sur ce chantier. Le catalogue complet de l'INR (355 ressources classées en 15 thèmes, liens vérifiés) tient la référence à jour : [**Boîte à outils du Numérique Responsable**](https://sustainableit-tools.isit-europe.org/).

| Outil / Ressource | Usage | Lien |
|---|---|---|
| 🟢 EcoIndex CLI | Poids des pages, CI/CD | <https://github.com/cnumr/EcoIndex_python> |
| 🟢 YellowLab Tools | Requêtes, perfs front | <https://yellowlab.tools/> |
| RequestMap | Cartographie des requêtes | <https://requestmap.webperf.tools/> |
| 🟢 GR491 (INR) | Référentiel d'éco-conception | <https://gr491.isit-europe.org/> |
| RGESN | Référentiel général d'éco-conception | <https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/> |
| 🟢 Green Claude (INR) | Audit d'éco-conception et sobriété IA directement dans Claude Code | [Présentation](https://institut-du-numerique-responsable.github.io/green-claude/) · [dépôt](https://github.com/Institut-du-Numerique-Responsable/green-claude) |
| 🟢 Green Skill (INR) | Règles RGESN/GR491/Opquast/RGAA pour 11 assistants IA de code (Copilot, Cursor, Continue, Gemini CLI…) | [Présentation](https://institut-du-numerique-responsable.github.io/green-skill/) · [dépôt](https://github.com/Institut-du-Numerique-Responsable/green-skill) |

## Fiches liées

- [C2 — Maîtriser le cycle de vie des données](C2-cycle-vie-donnees.md)
- [M1 — Faire l'état des lieux](M1-diagnostic.md)
- [D1 — Mettre en œuvre et contrôler la conformité](D1-conformite.md)
