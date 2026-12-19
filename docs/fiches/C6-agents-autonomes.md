---
id: C6
titre: Encadrer les agents autonomes dans le SI
description: >-
  Fixer les droits, les budgets de ressources et les points d'arrêt humains des agents d'IA qui agissent dans le SI, puis suivre leur consommation réelle.
theme: Conception sobre
statut: brouillon
proprietaire: INR/ISIT
contributeurs: []
reviewers: []
version: 0.1
maj: 2026-12-19
nouveaute: 2027
fiches_liees: [C3, C4, I3, D1, M2]
---

# C6 — Encadrer les agents autonomes dans le SI

> **Public cible.** Architectes, responsables de produit, équipes d'exploitation et de sécurité, métiers qui délèguent une tâche à un agent, DPO.

## Objectif

Décider ce qu'un agent d'IA a le droit de faire dans le SI, avec quelles ressources et sous quel contrôle humain. Un agent enchaîne des appels sans qu'une personne valide chaque étape : sans limite écrite, sa consommation et ses erreurs se multiplient avec lui.

!!! tip "À retenir"
    Un agent reçoit trois limites écrites avant sa mise en service : ce qu'il a le
    droit de faire, combien de ressources il peut consommer, et comment un humain
    l'arrête.

## Contexte et enjeux

Un assistant répond à une question. Un agent poursuit un but : il planifie, appelle des outils, lit le résultat et recommence jusqu'à estimer avoir fini. Une seule demande peut donc déclencher des dizaines d'appels à un modèle et à des services du SI. La fiche [C3](C3-ia-sobre.md) traite la sobriété d'un service d'IA ; celle-ci traite l'autonomie qu'on lui accorde.

Trois risques s'ajoutent à ceux de C3. **La consommation ne se voit plus** : personne ne compte les appels d'une boucle qui tourne la nuit. **L'erreur se propage** : un agent qui se trompe agit sur des données et des systèmes réels, et un second agent peut reprendre son résultat. **La supervision a un coût** : relire les actions d'un agent prend du temps humain, que le gain annoncé oublie souvent.

Le Cigref propose de proportionner l'autonomie aux actions confiées
([Cigref, *Déploiement des IA agentiques à l'échelle*, décembre 2026](https://www.cigref.fr/deploiement-des-ia-agentiques-a-lechelle-gouvernance-architectures-et-modeles-operationnels)). Cette fiche reprend ce principe et y ajoute un budget de ressources. Voir le [guide](../guide-unifie.md#26-pilier-5-architecture-logicielle-sobre-eco-conception).

!!! note "Fiche ouverte en décembre 2026"
    Le GT AIR a retenu ce sujet pour 2027. Cette première version pose le cadre.
    Elle ne contient aucun chiffre : le GT les ajoutera à partir de cas mesurés.

!!! warning "Point de vigilance"
    Ne donnez jamais à un agent les droits de la personne qui le lance. Toute action
    irréversible (supprimer, payer, publier) passe par un accord humain. Suivez la
    consommation totale, pas seulement le coût par tâche.

## Étapes de mise en œuvre

1. **Questionner le besoin.** Appliquer la règle des 3U de [C1](C1-eco-conception-services.md) avant de créer un agent. Vérifier qu'un traitement classique, une règle ou un simple appel à un modèle ne suffit pas.

2. **Inscrire l'agent à l'inventaire.** Décrire sa finalité, son responsable, le modèle appelé, les outils et les données auxquels il accède. Cet inventaire prolonge celui des systèmes d'IA de [C3](C3-ia-sobre.md) et sert la classification par niveau de risque de l'AI Act ([D1](D1-conformite.md)).

3. **Graduer l'autonomie.** Classer chaque action de l'agent dans un niveau :

    | Niveau | L'agent peut | Exemple |
    |---|---|---|
    | Lire | Consulter des données | Chercher un dossier |
    | Proposer | Préparer une action qu'une personne valide | Rédiger une réponse à envoyer |
    | Agir, action réversible | Exécuter et tracer | Créer un ticket |
    | Agir, action irréversible | Exécuter après accord humain | Supprimer, payer, publier |

4. **Limiter les droits.** Donner à l'agent un compte propre, avec les seuls accès nécessaires à sa tâche. Lui interdire les droits de la personne qui l'a lancé.

5. **Fixer un budget de ressources.** Écrire pour chaque agent un nombre maximal d'appels par tâche, un nombre maximal d'itérations, une durée limite et un plafond par jour. L'agent s'arrête et rend la main quand il atteint une limite.

6. **Prévoir l'arrêt.** Donner à l'exploitation un moyen de suspendre un agent, et tester ce moyen. Décrire comment annuler ses dernières actions.

7. **Tracer.** Journaliser chaque action : qui a lancé l'agent, quels outils il a appelés, quelles données il a lues ou modifiées, combien d'appels il a consommés. Fixer la durée de conservation de ces journaux ([C2](C2-cycle-vie-donnees.md)).

8. **Mesurer le service rendu et le total.** Suivre l'énergie et le nombre d'appels par tâche aboutie, puis le volume global. Un agent sobre par tâche peut augmenter la consommation totale s'il multiplie les tâches. Compter aussi le temps humain de supervision.

9. **Réviser et retirer.** Revoir chaque agent à date fixe : usage réel, taux de tâches abouties, incidents, consommation. Retirer ceux que personne n'utilise, avec leurs accès.

## Livrables attendus

- un inventaire des agents, avec un responsable par agent ;
- une grille d'autonomie par type d'action ;
- un budget de ressources par agent ;
- une procédure d'arrêt et de reprise par un humain, testée ;
- un journal des actions, avec sa durée de conservation ;
- un bilan périodique : service rendu, consommation, supervision, incidents.

## Indicateurs et objectifs

- **KPI** : part des agents inscrits à l'inventaire avec un responsable ; part des agents dotés d'un budget de ressources ; nombre d'appels par tâche aboutie ; taux de tâches abouties sans reprise humaine ; nombre d'arrêts sur dépassement de budget ; temps de supervision par agent.
- ***OKR*** : ce semestre, chaque agent en production figure à l'inventaire, a un budget de ressources et une procédure d'arrêt testée ; la consommation par tâche aboutie a une valeur de départ mesurée.

## Pièges à éviter

- Donner à l'agent les droits de son utilisateur.
- Laisser tourner une boucle sans limite d'itérations ni plafond.
- Mesurer le coût par tâche et ignorer le volume total.
- Oublier le temps de supervision dans le calcul du gain.
- Enchaîner des agents sans contrôle entre eux. L'erreur du premier devient l'entrée du second.
- Garder en service un agent que personne ne suit.

## Outils et ressources

*🟢 = outil open source ; les outils sans pastille ne le sont pas (ou partiellement).*

> Cette sélection ne retient que les outils mobilisables sur ce chantier. Le catalogue complet de l'INR (355 ressources classées en 15 thèmes, liens vérifiés) tient la référence à jour : [**Boîte à outils du Numérique Responsable**](https://sustainableit-tools.isit-europe.org/).

| Catégorie | Outil / Ressource | Usage | Lien |
|---|---|---|---|
| Cadre | Cigref, *Déploiement des IA agentiques à l'échelle* (2026) | Gouvernance, architecture et autonomie proportionnée | <https://www.cigref.fr/deploiement-des-ia-agentiques-a-lechelle-gouvernance-architectures-et-modeles-operationnels> |
| Mesure | 🟢 **EcoLogits** (GenAI Impact) | Empreinte des appels aux API de LLM, par requête | <https://ecologits.ai> |
| Gouvernance | **Charte IA Responsable** (INR) | Cadre d'engagement pour une IA éthique et éco-responsable | <https://charter.isit-europe.org/charte-ia/?lang=fr_FR> |
| Formation | 🟢 **MOOC IA Responsable** (Académie NR) | Acculturation des équipes | <https://www.academie-nr.org/mooc-ia/fr/index.html> |

## Fiches liées

- [C3 — Concevoir et exploiter des services d'IA sobres](C3-ia-sobre.md)
- [C4 — Résorber la dette d'intégration](C4-dette-integration.md)
- [C7 — Maîtriser les applications créées par prompt](C7-applications-par-prompt.md)
- [I3 — Arbitrer résilience et sobriété](I3-resilience.md)
- [D1 — Mettre en œuvre et contrôler la conformité](D1-conformite.md)

<!-- Notes de coédition (interne au GT, non publiées sur le site) :
     Fiche créée le 2026-12-19 à partir de la priorité 2027 retenue à l'atelier
     du GT AIR. À instruire par le GT : cas réel, mesures, valeurs de budget. -->
