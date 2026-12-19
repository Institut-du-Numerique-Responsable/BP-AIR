---
id: M1
titre: Faire l'état des lieux (diagnostic)
description: >-
  Réaliser le diagnostic initial d'un système d'information : empreinte environnementale, volet social et maturité numérique responsable.
theme: Mesure et diagnostic
statut: brouillon
proprietaire: INR/ISIT
contributeurs: [Guillaume Gallon]
reviewers: []
version: 0.2
maj: 2026-12-19
fiches_liees: [G3, G4, M2]
---

# M1 — Faire l'état des lieux (diagnostic)

> **Public cible.** Architectes, équipes d'exploitation et d'infrastructure, développeurs, spécialistes des données et équipes RSE.

## Objectif

Établir la situation de référence du SI : son empreinte environnementale, ses effets sociaux et le niveau de maturité de l'organisation. Chaque progrès se mesure ensuite par rapport à elle.

!!! tip "À retenir"
    Un premier résultat rapide, avec ses hypothèses écrites, vaut mieux qu'un
    inventaire parfait livré dans un an. Regardez au-delà du carbone : ressources,
    accessibilité, usage réel.

## Contexte et enjeux

Le diagnostic conditionne la suite. Sans base de référence, vous ne pouvez ni prioriser les objectifs ([G3](G3-objectifs-odd.md)), ni construire la feuille de route ([G4](G4-feuille-de-route.md)), ni prouver un progrès ([M2](M2-pilotage-kpi.md)). Voir le [guide](../guide-unifie.md#27-pilier-6-mesure-et-pilotage-lequation-de-kaya-appliquee-au-si).

Le carbone ne suffit pas. La fabrication du matériel consomme des métaux et de l'eau que le bilan de gaz à effet de serre ne montre pas. Un service inaccessible exclut des utilisateurs, quelle que soit son empreinte. Un diagnostic utile regarde donc plusieurs critères environnementaux, l'accessibilité et l'usage réel des services.

Un premier diagnostic repose sur des données incomplètes. Un résultat rapide, avec ses hypothèses écrites, vaut mieux qu'un inventaire parfait livré dans un an. Vous affinez à chaque exercice.

!!! warning "Point de vigilance"
    Marquez chaque valeur estimée comme telle, et gardez le même périmètre d'une
    année à l'autre. Si le périmètre change, recalculez la référence avant de
    comparer.

## Étapes de mise en œuvre

1. **Fixer le périmètre et l'année de référence.** Dire quelles entités, quels sites et quels services le diagnostic couvre. Inclure les services achetés : cloud, SaaS, prestations.

2. **Collecter l'inventaire.** Recenser les postes et terminaux, les serveurs, le stockage, les équipements réseau, les applications et les volumes de données. Relever pour chaque famille le nombre, l'âge et la durée de vie constatée. Partir des outils existants : gestion de parc, CMDB, factures, consoles des fournisseurs de cloud.

3. **Mesurer les consommations.** Relever la consommation électrique des salles et des équipements quand un compteur ou une sonde existe. Ailleurs, estimer à partir des puissances et des durées d'usage, et marquer la valeur comme estimée.

4. **Calculer l'empreinte.** Établir le bilan de gaz à effet de serre du SI sur les trois scopes, fabrication du matériel comprise. Ajouter les critères disponibles : ressources, eau, énergie primaire. WeNR estime l'empreinte et la maturité du SI.

5. **Auditer les services.** Sur les applications les plus utilisées, mesurer l'éco-conception (EcoIndex, poids des pages, requêtes) et l'accessibilité (RGAA ou WCAG). Voir [C1](C1-eco-conception-services.md) et [C5](C5-accessibilite.md).

6. **Mesurer l'usage et les données.** Relever le taux d'usage réel des applications et des fonctionnalités, la part de données jamais consultées et le taux d'occupation des serveurs. Ces mesures alimentent [C2](C2-cycle-vie-donnees.md) et [I1](I1-infrastructures.md).

7. **Regarder les effets sociaux.** Interroger les collaborateurs sur leurs usages, leurs difficultés et leurs attentes. Relever la part des services accessibles, les conditions de fin de vie du matériel et les engagements sociaux des principaux fournisseurs ([V1](V1-maturite-parties-prenantes.md)).

8. **Évaluer la maturité.** Situer l'organisation sur ses pratiques : gouvernance, achats, conception, exploitation, formation. Faire relire l'auto-évaluation par une personne extérieure à l'équipe.

9. **Restituer.** Présenter les résultats, les hypothèses et les limites. Désigner les trois ou quatre postes qui pèsent le plus : ils orientent la feuille de route.

## Livrables attendus

- un inventaire daté, avec ses sources et son taux de couverture ;
- un bilan de gaz à effet de serre du SI sur les trois scopes, et les autres critères disponibles ;
- les rapports d'audit des services critiques ;
- une synthèse de l'enquête auprès des collaborateurs ;
- une évaluation de maturité ;
- une note de méthode : périmètre, hypothèses, données estimées, limites.

## Indicateurs et objectifs

- **KPI** : taux de couverture de l'inventaire ; part des données mesurées par rapport aux données estimées ; nombre de services audités sur le nombre prévu ; taux de réponse à l'enquête.
- ***OKR*** : ce semestre, l'organisation dispose d'un premier bilan sur les trois scopes, d'un audit de chaque application critique et d'un score de maturité.

## Pièges à éviter

- Mesurer sans relier les résultats à un plan d'action.
- Ne regarder que le carbone, et oublier les ressources, l'accessibilité, les données et le social.
- Attendre un inventaire complet pour publier un premier résultat.
- Présenter une valeur estimée comme une mesure.
- S'évaluer avec complaisance. Faire relire la maturité par une personne extérieure.
- Changer de périmètre d'une année à l'autre sans recalculer la référence.

## Outils et ressources

*🟢 = outil open source ; les outils sans pastille ne le sont pas (ou partiellement).*

> Cette sélection ne retient que les outils mobilisables sur ce chantier. Le catalogue complet de l'INR (355 ressources classées en 15 thèmes, liens vérifiés) tient la référence à jour : [**Boîte à outils du Numérique Responsable**](https://sustainableit-tools.isit-europe.org/).

| Outil / Ressource | Usage | Lien |
|---|---|---|
| 🟢 WeNR | Empreinte GES + maturité NR du SI | <https://wenr.isit-europe.org/> |
| 🟢 MyImpact (INR/ISIT) | Calculateur d'empreinte individuelle (enquête/sensibilisation) | <https://myimpact.isit-europe.org/fr/> |
| 🟢 NumEcoEval | Évaluation environnementale des SI | — |
| 🟢 DataVizta (Boavizta) | Impact fabrication/usage | <https://dataviz.boavizta.org/> |
| 🟢 EcoIndex CLI | Audit éco-conception | <https://github.com/cnumr/EcoIndex_python> |
| 🟢 GPC-ONR (INR) | Auto-évaluation participative de la démarche NR, en complément des mesures techniques | <https://github.com/Institut-du-Numerique-Responsable/GPC-ONR> |
| 🟢 Tanaguru | Accessibilité (RGAA/WCAG) | — |

## Fiches liées

- [G3 — Identifier et prioriser les objectifs](G3-objectifs-odd.md)
- [G4 — Construire la feuille de route](G4-feuille-de-route.md)
- [M2 — Pilotage et tableau de bord KPI](M2-pilotage-kpi.md)

<!-- Notes de coédition (interne au GT, non publiées sur le site) :
     Fiche étoffée le 2026-12-19 : étapes détaillées, livrables, objections,
     objectifs rapportés à une valeur de départ. Ajouts à relire et à valider
     par le GT. -->
