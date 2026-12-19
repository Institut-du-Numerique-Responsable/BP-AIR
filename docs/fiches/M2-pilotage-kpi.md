---
id: M2
titre: Pilotage et tableau de bord KPI
description: >-
  Piloter une démarche numérique responsable par les KPI : indicateurs multidimensionnels, tableau de bord et boucle Mesurer → Agir → Apprendre → Ajuster.
theme: Mesure et diagnostic
statut: brouillon
proprietaire: INR/ISIT
contributeurs: [Guillaume Gallon]
reviewers: []
version: 0.2
maj: 2026-12-19
fiches_liees: [M1, D2]
---

# M2 — Pilotage et tableau de bord KPI

> **Public cible.** Architectes, RSE, DSI, FinOps, Communication (consommateurs des indicateurs).

## Objectif

Suivre la démarche dans la durée : quelques indicateurs par couche, un tableau de bord tenu à jour, et une revue régulière qui débouche sur des décisions.

!!! tip "À retenir"
    Une dizaine d'indicateurs suffit au tableau de bord de la direction. Chacun a un
    responsable, une cible et une décision qui en dépend.

## Contexte et enjeux

Le diagnostic ([M1](M1-diagnostic.md)) donne le point de départ, le pilotage montre l'évolution. Un indicateur sert quand il a un responsable, une cible et une décision qui en dépend. Voir le [guide](../guide-unifie.md#27-pilier-6-mesure-et-pilotage-lequation-de-kaya-appliquee-au-si).

Le guide propose deux grilles. L'**équation de Kaya** appliquée au SI décompose le CO₂ en quatre leviers : intensité carbone de l'énergie, efficience énergétique du calcul, efficacité du SI et sobriété des services. La **matrice des KPI** croise les couches d'architecture avec les axes du numérique responsable et le triptyque People / Planet / Profit. La première montre où agir. La seconde vous évite de ne suivre que le carbone.

!!! warning "Point de vigilance"
    L'équation de Kaya part de l'énergie consommée : elle ne compte pas la
    fabrication du matériel. Suivez à part la durée de vie des équipements. Ne fixez
    aucune cible avant de connaître la valeur de départ.

## Étapes de mise en œuvre

1. **Partir des objectifs.** Reprendre les objectifs prioritaires de [G3](G3-objectifs-odd.md) et les actions de [G4](G4-feuille-de-route.md). Donner un ou deux indicateurs à chaque objectif.

2. **Choisir peu d'indicateurs.** Viser une dizaine d'indicateurs pour le tableau de bord de la direction, répartis sur les couches : fonctionnelle, applicative et données, technique, matérielle. Les équipes gardent leurs indicateurs détaillés à leur niveau.

3. **Décrire chaque indicateur.** Écrire sa définition, sa formule, sa source, sa fréquence, son responsable, sa valeur de départ et sa cible. Deux personnes doivent obtenir le même résultat à partir de cette description.

4. **Relier les indicateurs aux leviers de Kaya.** Classer chaque indicateur sous le levier qu'il mesure. Un levier sans indicateur signale un angle mort.

5. **Automatiser la collecte.** Brancher les sources existantes : sondes, journaux, exports des consoles cloud, outil de gestion de parc. Réserver la saisie manuelle aux données sans autre source, et dater chaque valeur.

6. **Construire le tableau de bord.** Utiliser l'outil déjà en place dans l'organisation (Grafana, Power BI ou équivalent). Afficher pour chaque indicateur la valeur, la cible, la tendance et la date de mise à jour.

7. **Instituer la revue.** Réunir chaque trimestre les responsables d'indicateurs et le sponsor. Pour chaque écart, décider : corriger l'action, revoir la cible ou abandonner l'indicateur.

8. **Rattacher au reporting de l'organisation.** Relier les indicateurs aux scopes du bilan de gaz à effet de serre et aux ODD retenus. Le tableau de bord fournit ensuite les preuves de [D1](D1-conformite.md) et de [D2](D2-communiquer-valoriser.md).

## Exemples d'indicateurs

| Couche | Indicateur | Ce qu'il mesure |
|---|---|---|
| Fonctionnelle | Taux d'usage réel des fonctionnalités | Sobriété (levier de Kaya) |
| Applicative et données | Part des données consultées dans l'année | Sobriété (levier de Kaya) |
| Applicative et données | Part des applications conformes au RGAA | Inclusion |
| Technique | Calcul consommé par transaction métier | Efficacité du SI (levier de Kaya) |
| Matérielle | Énergie consommée par unité de calcul | Efficience énergétique (levier de Kaya) |
| Matérielle | Part d'électricité bas-carbone de l'hébergement | Intensité carbone (levier de Kaya) |
| Matérielle | Durée de vie constatée des équipements | Fabrication, que la formule de Kaya ne compte pas |

## Livrables attendus

- un dictionnaire des indicateurs ;
- un tableau de bord en production, avec ses dates de mise à jour ;
- un calendrier des revues ;
- un relevé des décisions prises à chaque revue.

## Indicateurs et objectifs

- **KPI** : part des indicateurs collectés par un automate ; âge de la donnée la plus ancienne du tableau de bord ; part des objectifs prioritaires dotés d'un indicateur ; nombre de décisions prises en revue.
- ***OKR*** : ce semestre, le tableau de bord est en production, la première revue trimestrielle a eu lieu et chaque objectif prioritaire de [G3](G3-objectifs-odd.md) a un indicateur avec sa valeur de départ.

## Pièges à éviter

- Multiplier les indicateurs au point que personne ne les regarde.
- Mesurer le seul carbone et oublier l'inclusion, les données, l'éthique et la résilience.
- Laisser le tableau de bord sans mise à jour. Il perd son crédit en un trimestre.
- Suivre un indicateur sans responsable ni cible.
- Fixer une cible avant de connaître la valeur de départ.
- Changer une formule en cours de route sans recalculer l'historique.

## Outils et ressources

*🟢 = outil open source ; les outils sans pastille ne le sont pas (ou partiellement).*

> Cette sélection ne retient que les outils mobilisables sur ce chantier. Le catalogue complet de l'INR (355 ressources classées en 15 thèmes, liens vérifiés) tient la référence à jour : [**Boîte à outils du Numérique Responsable**](https://sustainableit-tools.isit-europe.org/).

| Outil / Ressource | Usage | Lien |
|---|---|---|
| 🟢 WeNR | Empreinte GES + maturité du SI | <https://wenr.isit-europe.org/> |
| 🟢 MyImpact (INR/ISIT) | Calculateur d'empreinte individuelle | <https://myimpact.isit-europe.org/fr/> |
| ImpactCO₂ (ADEME) | Conversion / vulgarisation | <https://impactco2.fr/outils/numerique> |

## Fiches liées

- [M1 — Faire l'état des lieux](M1-diagnostic.md)
- [D2 — Communiquer, valoriser et labelliser](D2-communiquer-valoriser.md)

<!-- Notes de coédition (interne au GT, non publiées sur le site) :
     Fiche nouvelle : extraite et développée à partir du pilotage évoqué dans
     l'ancienne fiche C2. À enrichir par le GT (choix du référentiel KPI,
     exemples concrets par couche). -->

<!-- Notes de coédition (interne au GT, non publiées sur le site) :
     Fiche étoffée le 2026-12-19 : étapes détaillées, livrables, objections,
     objectifs rapportés à une valeur de départ. Ajouts à relire et à valider
     par le GT. -->
