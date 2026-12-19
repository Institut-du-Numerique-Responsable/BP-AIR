---
id: C2
titre: Maîtriser le cycle de vie des données
description: >-
  Maîtriser le cycle de vie des données pour réduire leur poids dans le SI : dark data (≈52 %), données ROT (≈33 %), archivage et purge.
theme: Conception sobre
statut: brouillon
proprietaire: INR/ISIT
contributeurs: [Guillaume Gallon]
reviewers: []
version: 0.2
maj: 2026-12-19
fiches_liees: [C1, I1, M1]
---

# C2 — Maîtriser le cycle de vie des données

> **Public cible.** Architectes des données, administrateurs de bases de données, développeurs, métiers responsables des données et DPO.

## Objectif

Réduire les volumes stockés en repérant les données redondantes, obsolètes, inutilisées ou dépourvues de contexte, puis empêcher qu'elles reviennent.

!!! tip "À retenir"
    Nettoyer une fois ne suffit pas. Appliquez une durée de conservation dès la
    création de la donnée, sinon les volumes remontent au projet suivant.

## Contexte et enjeux

Les organisations accumulent des données sans définir leur durée de conservation, leur valeur ni leur responsable. Ces données inutilisées, ainsi que les données redondantes, obsolètes ou triviales (ROT), mobilisent des infrastructures et de l'énergie. Chaque donnée gardée existe en plusieurs exemplaires : réplication, sauvegardes, environnements de test. Elles peuvent aussi fausser les décisions. Voir le [guide](../guide-unifie.md#24-pilier-3-cycle-de-vie-architecture-services-donnees), qui cite un ordre de grandeur d'éditeur : mesurez votre propre part.

Une donnée sans valeur aujourd'hui peut en créer demain : supprimez-la avec discernement. Le nettoyage ponctuel ne suffit pas non plus. Sans règle de conservation appliquée dès la création, les volumes remontent au projet suivant.

!!! warning "Point de vigilance"
    Faites valider chaque suppression par le responsable de la donnée, et archivez
    en cas de doute. Les parts de *dark data* citées dans le guide viennent d'une
    étude d'éditeur : mesurez les vôtres.

## Étapes de mise en œuvre

1. **Nommer un responsable par domaine de données.** Il décide de la valeur, de la durée de conservation et de la suppression. Sans lui, personne n'ose effacer.

2. **Cataloguer.** Tenir un **catalogue** ou registre qui décrit chaque jeu de données : source, responsable, finalité, fraîcheur, volume, sensibilité. Commencer par les plus gros volumes.

3. **Fixer les durées de conservation.** Les définir avec les métiers et le DPO. Le **RGPD** limite la conservation des données personnelles à la durée nécessaire à leur finalité et ouvre un droit à l'effacement ; d'autres textes imposent au contraire un archivage.

4. **Qualifier la température.** Classer les données en **chaud** ou **froid** selon la fréquence d'accès, et adapter le **support de stockage** : rapide pour les données chaudes, archivage pour les froides.

5. **Mesurer avant de nettoyer.** Relever les volumes par âge et par date de dernier accès, les doublons et le nombre de copies. Cette mesure sert de référence à [M1](M1-diagnostic.md).

6. **Mener des campagnes de décommissionnement.** Traiter les dark data et les ROT par lots. Faire valider chaque suppression par le responsable, archiver quand un doute subsiste, puis mesurer le volume libéré, sauvegardes comprises.

7. **Automatiser le cycle.** Appliquer les règles d'expiration, d'archivage et de purge dès la création de la donnée, dans les outils de stockage et les applications.

8. **Documenter le contexte.** Décrire la source, la fraîcheur et l'échantillonnage de chaque jeu. Une donnée sans contexte se duplique et introduit des biais.

9. **Prévenir la rechute.** Demander à chaque projet de déclarer ses données, leur durée de conservation et leur responsable avant la mise en service.

## Livrables attendus

- un catalogue des données, avec un responsable par domaine ;
- une politique de conservation et d'archivage ;
- un état des volumes par âge, par température et par nombre de copies ;
- un bilan de chaque campagne : volumes libérés, décisions prises ;
- des règles d'expiration actives dans les outils.

## Indicateurs et objectifs

- **KPI** : taux de données ROT ; taux de redondance ; part des données cataloguées ; part des jeux de données dotés d'une durée de conservation ; volume de stockage libéré par campagne.
- ***OKR*** : ce semestre, le catalogue couvre les domaines les plus volumineux et une première campagne de décommissionnement a réduit le volume stocké par rapport à la mesure de départ.

## Pièges à éviter

- **Tout effacer.** Une donnée sans valeur aujourd'hui peut en créer demain.
- Dupliquer faute de catalogue, et ne plus savoir quelle copie fait référence.
- Négliger la gouvernance. Le problème revient à chaque projet.
- Compter le volume libéré sans vérifier les sauvegardes et les copies.
- Déplacer les données vers un stockage moins cher et considérer le sujet clos.

## Outils et ressources

*🟢 = outil open source ; les outils sans pastille ne le sont pas (ou partiellement).*

> Cette sélection ne retient que les outils mobilisables sur ce chantier. Le catalogue complet de l'INR (355 ressources classées en 15 thèmes, liens vérifiés) tient la référence à jour : [**Boîte à outils du Numérique Responsable**](https://sustainableit-tools.isit-europe.org/).

| Outil / Ressource | Usage | Lien |
|---|---|---|
| RGPD / CNIL | Conservation, effacement | <https://www.cnil.fr> |

## Fiches liées

- [C1 — Éco-concevoir les services numériques](C1-eco-conception-services.md)
- [I1 — Optimiser infrastructures et environnements](I1-infrastructures.md)
- [M1 — Faire l'état des lieux](M1-diagnostic.md)

<!-- Notes de coédition (interne au GT, non publiées sur le site) :
     Fiche étoffée le 2026-12-19 : étapes détaillées, livrables, objections,
     objectifs rapportés à une valeur de départ. Ajouts à relire et à valider
     par le GT. -->
