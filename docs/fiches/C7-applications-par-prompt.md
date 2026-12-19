---
id: C7
titre: Maîtriser les applications créées par prompt
description: >-
  Donner un responsable, des vérifications et une date de revue aux applications que les métiers ou les équipes génèrent avec une IA, du prototype au retrait.
theme: Conception sobre
statut: brouillon
proprietaire: INR/ISIT
contributeurs: []
reviewers: []
version: 0.1
maj: 2026-12-19
nouveaute: 2027
fiches_liees: [C1, C4, C5, C6, I3]
---

# C7 — Maîtriser les applications créées par prompt

> **Public cible.** Métiers qui créent leurs outils, développeurs, architectes, équipes d'exploitation et de sécurité, DSI.

## Objectif

Garder la maîtrise des applications qu'une personne obtient en décrivant son besoin à une IA. Chaque application reçoit un responsable, des vérifications proportionnées à son usage et une date de revue ou de retrait.

!!! tip "À retenir"
    Générer une application coûte peu, la maintenir coûte autant qu'avant. Chaque
    application partagée reçoit un responsable et une date de revue.

## Contexte et enjeux

Générer une application demande aujourd'hui quelques phrases. Un collaborateur d'un métier peut produire un outil en une heure, sans passer par la DSI. Le coût de création s'effondre ; le coût de maintenance, lui, reste entier. Le code doit toujours être compris, testé, corrigé, sécurisé, hébergé, puis retiré.

Le risque prolonge celui du *shadow IT* et de la dette décrite en [C4](C4-dette-integration.md) : des doublons d'outils existants, des logiciels orphelins quand leur auteur change de poste, des dépendances ajoutées sans examen, des copies de données, et des interfaces que personne n'a testées pour l'accessibilité. Chaque application en service occupe de l'hébergement et du stockage, qu'on s'en serve ou non.

Interdire ne fonctionne pas : la pratique existe déjà. Cette fiche propose un parcours proportionné, léger pour un prototype personnel, complet pour un service partagé. Voir le [guide](../guide-unifie.md#24-pilier-3-cycle-de-vie-architecture-services-donnees).

!!! note "Fiche ouverte en décembre 2026"
    Le GT AIR a retenu ce sujet pour 2027. Cette première version pose le cadre.
    Elle ne contient aucun chiffre : le GT les ajoutera à partir de cas mesurés.

!!! warning "Point de vigilance"
    Interdire la pratique la pousse hors de vue. Un code que personne d'autre que
    son auteur ne sait relire reste un prototype : ne le partagez pas.

## Étapes de mise en œuvre

1. **Chercher l'existant.** Avant de générer, vérifier dans le catalogue du SI qu'aucun service ne répond déjà au besoin (règle des 3U, [C1](C1-eco-conception-services.md)).

2. **Classer l'application.** Appliquer des exigences selon l'usage :

    | Catégorie | Usage | Exigences |
    |---|---|---|
    | Prototype | Une personne, données de test, durée courte | Déclaration, date de fin |
    | Outil d'équipe | Quelques utilisateurs, données internes | Responsable, code versionné, revue par un pair, date de revue |
    | Service | Usage large, données sensibles ou lien avec le SI | Parcours complet de la DSI : sécurité, accessibilité, exploitation |

3. **Nommer un responsable.** Inscrire l'application et son responsable à l'inventaire dès qu'elle sort du prototype. Désigner qui reprend si cette personne part.

4. **Donner des consignes à l'outil de génération.** Fournir à l'assistant les conventions de l'organisation : architecture, langages admis, dépendances autorisées, règles d'éco-conception et d'accessibilité. Limiter la génération à ce qu'un humain relira.

5. **Faire relire par un humain.** Une autre personne que l'auteur doit pouvoir comprendre le code, le tester et le corriger. Si personne n'y parvient, l'application reste un prototype.

6. **Vérifier avant le partage.** Contrôler les dépendances, les secrets présents dans le code, les données utilisées, l'accessibilité ([C5](C5-accessibilite.md)) et le poids du service ([C1](C1-eco-conception-services.md)).

7. **Héberger dans un cadre commun.** Proposer un environnement mutualisé plutôt qu'un hébergement par application. Y mesurer l'usage et les ressources consommées.

8. **Fixer une date de revue.** À l'échéance, vérifier l'usage réel. Prolonger, fusionner avec un outil voisin ou retirer.

9. **Retirer proprement.** Supprimer l'application, ses données, ses accès et ses environnements ([C2](C2-cycle-vie-donnees.md)). Mettre l'inventaire à jour.

## Livrables attendus

- un inventaire des applications générées, avec leur catégorie et leur responsable ;
- un parcours écrit par catégorie, du prototype au service ;
- des consignes de génération communes pour les assistants de code ;
- une liste de vérifications avant le partage ;
- un environnement d'hébergement mutualisé ;
- un calendrier des revues et un registre des retraits.

## Indicateurs et objectifs

- **KPI** : nombre d'applications générées inscrites à l'inventaire ; part de ces applications dotées d'un responsable et d'une date de revue ; part relue par une autre personne que l'auteur ; taux d'usage réel à la date de revue ; nombre d'applications retirées ou fusionnées ; nombre de doublons d'un service existant.
- ***OKR*** : ce semestre, l'organisation publie son parcours par catégorie, inscrit à l'inventaire les applications déjà partagées et tient une première revue qui prolonge, fusionne ou retire chacune.

## Pièges à éviter

- Interdire la pratique. Elle continue hors de vue.
- Traiter un prototype personnel comme un service, ou l'inverse.
- Laisser une application sans responsable après le départ de son auteur.
- Accepter un code que personne ne sait relire.
- Générer une nouvelle application pour chaque besoin voisin.
- Oublier le retrait : données, accès et hébergement restent en place.

## Outils et ressources

*🟢 = outil open source ; les outils sans pastille ne le sont pas (ou partiellement).*

> Cette sélection ne retient que les outils mobilisables sur ce chantier. Le catalogue complet de l'INR (355 ressources classées en 15 thèmes, liens vérifiés) tient la référence à jour : [**Boîte à outils du Numérique Responsable**](https://sustainableit-tools.isit-europe.org/).

| Catégorie | Outil / Ressource | Usage | Lien |
|---|---|---|---|
| Code | 🟢 **Green Claude** (INR) | Pratiques de sobriété IA et audit d'éco-conception dans l'IDE | [Présentation](https://institut-du-numerique-responsable.github.io/green-claude/) · [dépôt](https://github.com/Institut-du-Numerique-Responsable/green-claude) |
| Code | 🟢 **Green Skill** (INR) | Règles d'éco-conception pour 11 assistants IA de code | [Présentation](https://institut-du-numerique-responsable.github.io/green-skill/) · [dépôt](https://github.com/Institut-du-Numerique-Responsable/green-skill) |
| Code | 🟢 **Creedengo** (ex-EcoCode) | Analyse statique du code généré avec SonarQube | <https://github.com/green-code-initiative/creedengo-rules-specifications> |
| Référentiel | 🟢 **GR491** (INR) | Critères de conception responsable à donner en consigne | <https://gr491.isit-europe.org/> |
| Cadre | Software Improvement Group, *State of Software 2026* | Observations d'un éditeur sur la qualité du code généré, à confronter à vos mesures | <https://www.softwareimprovementgroup.com/publications/state-of-software-2026/> |

## Fiches liées

- [C1 — Éco-concevoir les services numériques](C1-eco-conception-services.md)
- [C4 — Résorber la dette d'intégration](C4-dette-integration.md)
- [C5 — Accessibilité, levier de sobriété](C5-accessibilite.md)
- [C6 — Encadrer les agents autonomes dans le SI](C6-agents-autonomes.md)
- [I3 — Arbitrer résilience et sobriété](I3-resilience.md)

<!-- Notes de coédition (interne au GT, non publiées sur le site) :
     Fiche créée le 2026-12-19 à partir de la priorité 2027 retenue à l'atelier
     du GT AIR. À instruire par le GT : cas réel, seuils des catégories, mesures. -->
