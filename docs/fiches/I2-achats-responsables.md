---
id: I2
titre: Politique d'achats numériques responsables
description: >-
  Bâtir une politique d'achats numériques responsables : clausier NR, critères environnementaux et arbitrage entre empreinte, performance et coût.
theme: Infrastructure et matériel
statut: brouillon
proprietaire: INR/ISIT
contributeurs: [Guillaume Gallon]
reviewers: []
version: 0.2
maj: 2026-12-19
fiches_liees: [G4, I1, V1]
---

# I2 — Politique d'achats numériques responsables

> **Public cible.** Achats, DSI, architectes, juristes.

## Objectif

Encadrer l'acquisition de produits et services numériques pour réduire l'empreinte tout en garantissant performance économique et technique.

!!! tip "À retenir"
    L'achat fixe pour des années la durée de vie du matériel. Vérifiez dans l'ordre
    : prolonger, réparer, réaffecter, acheter du reconditionné, puis acheter du
    neuf.

## Contexte et enjeux

**La fabrication des équipements pèse 60 % de l'empreinte carbone du numérique en France** ([ADEME-Arcep, mise à jour de janvier 2025, p. 3](https://ecoresponsable.numerique.gouv.fr/docs/2024/etude-ademe-impacts-environnementaux-numerique.pdf)) : acheter du neuf « performant » sans avoir évalué le réemploi est un contresens. Sans les Achats, aucune politique matérielle ne tient. Voir le [guide](../guide-unifie.md#25-pilier-4-cycle-de-vie-du-materiel-et-economie-circulaire).

L'achat fixe pour des années la durée de vie du matériel, la dépendance à un fournisseur et les données dont vous disposerez pour mesurer. Une exigence absente du cahier des charges ne se rattrape pas en cours de contrat.

!!! warning "Point de vigilance"
    Une exigence absente du cahier des charges ne se rattrape pas en cours de
    contrat. Le RGESN est volontaire : seul votre cahier des charges le rend
    contractuel. Une clause sans notation ni suivi reste décorative.

## Étapes de mise en œuvre

1. **Interroger le besoin avant d'acheter.** Vérifier dans l'ordre : prolonger l'équipement en place, le réparer, réaffecter un équipement inutilisé, acheter du reconditionné, puis acheter du neuf.

2. **Poser les trois piliers de la politique.** Réduction à la source, critères environnementaux (réparabilité, écolabels TCO Certified ou EPEAT) et responsabilité sociale (droits humains dans la chaîne d'approvisionnement, recours aux ESAT).

3. **Écrire des critères par famille d'achat.**

    | Famille | Critères à demander |
    |---|---|
    | Matériel | Durée de garantie, disponibilité des pièces, réparabilité, écolabel, offre reconditionnée, reprise en fin de vie |
    | Logiciel et SaaS | Fonctionnement sur matériel ancien, durée de support, formats ouverts, réversibilité ([V2](V2-souverainete.md)) |
    | Hébergement et cloud | Données d'énergie, d'eau et d'empreinte fournies au client, localisation, taux d'occupation |
    | Prestations | Compétences en éco-conception et en accessibilité, référentiels appliqués (RGESN, RGAA) |

4. **Utiliser le Clausier NR de l'INR.** Reprendre ses questionnaires pour la sélection des candidats et ses clauses pour l'exécution (CCTP et CCAP).

5. **Pondérer pour peser.** Donner aux critères NR un poids qui peut changer le classement des offres, et comparer les offres en coût complet sur la durée de vie.

6. **Exiger la conformité au RGESN** pour tout nouveau service : le référentiel est volontaire, c'est votre cahier des charges qui le rend contractuel.

7. **Vérifier pendant l'exécution.** Demander les preuves prévues au contrat, tenir une revue annuelle avec le fournisseur et appliquer les pénalités. La fiche [V1](V1-maturite-parties-prenantes.md) évalue sa maturité.

8. **Organiser la fin de vie.** Prévoir dès l'achat le réemploi interne, le don, la reprise ou la filière DEEE, avec une traçabilité.

9. **S'appuyer sur le dispositif RFAR.** La charte et le label d'État Relations fournisseurs et achats responsables, adossés à l'ISO 20400, structurent la démarche.

## Livrables attendus

- une politique d'achats numériques responsables, validée par les Achats et la DSI ;
- une grille de critères par famille d'achat, avec sa pondération ;
- des clauses types pour les cahiers des charges ;
- un suivi annuel des preuves fournies par les principaux fournisseurs ;
- un registre des équipements sortis du parc et de leur destination.

## Répondre aux objections

| Objection | Réponse à travailler |
|---|---|
| « Le reconditionné est moins fiable » | Exiger une garantie et un niveau de qualité, puis commencer par un lot pilote. |
| « C'est plus cher » | Comparer en coût complet : achat, énergie, maintenance, durée de vie, reprise. |
| « Ces critères écartent des candidats » | Lier chaque critère à l'objet du marché et le proportionner au montant. |
| « Le fournisseur ne donnera pas ces données » | Les demander dès la consultation : après la signature, vous n'avez plus de levier. |

## Indicateurs et objectifs

- **KPI** : part des appels d'offres qui intègrent des clauses NR ; poids moyen des critères NR dans la notation ; part de matériel reconditionné dans les acquisitions ; durée de vie constatée des équipements ; part des équipements sortis du parc avec une destination tracée.
- ***OKR*** : cette année, les Achats et la DSI valident la politique, chaque nouvel appel d'offres numérique porte des clauses NR, et la part de matériel reconditionné dépasse celle de l'année de référence, avec une cible fixée après le diagnostic ([M1](M1-diagnostic.md)).

## Pièges à éviter

- Écrire des clauses NR décoratives, sans notation ni suivi au contrat.
- Acheter du neuf « performant » sans avoir évalué le réemploi (la fabrication pèse 60 % de l'empreinte carbone du numérique).
- Négliger la dimension sociale au profit du seul carbone.
- Renouveler un parc à date fixe, quel que soit l'état des équipements.
- Oublier la fin de vie au moment de l'achat.

## Outils et ressources

*🟢 = outil open source ; les outils sans pastille ne le sont pas (ou partiellement).*

> Cette sélection ne retient que les outils mobilisables sur ce chantier. Le catalogue complet de l'INR (355 ressources classées en 15 thèmes, liens vérifiés) tient la référence à jour : [**Boîte à outils du Numérique Responsable**](https://sustainableit-tools.isit-europe.org/).

| Outil / Ressource | Usage | Lien |
|---|---|---|
| 🟢 Clausier NR (INR) | Clauses CCTP/CCAP | <https://institutnr.org/clausier-numerique-ecoresponsable> |
| Dispositif RFAR | Charte + Label d'État (ISO 20400) | <https://www.economie.gouv.fr/mediateur-des-entreprises> |
| Guide achats responsables (DINUM) | Achats | <https://ecoresponsable.numerique.gouv.fr/publications/guide-pratique-achats-numeriques-responsables/> |

## Fiches liées

- [G4 — Construire la feuille de route](G4-feuille-de-route.md)
- [I1 — Optimiser infrastructures et environnements](I1-infrastructures.md)
- [V1 — Évaluer la maturité des parties prenantes](V1-maturite-parties-prenantes.md)

<!-- Notes de coédition (interne au GT, non publiées sur le site) :
     Fiche étoffée le 2026-12-19 : étapes détaillées, livrables, objections,
     objectifs rapportés à une valeur de départ. Ajouts à relire et à valider
     par le GT. -->
