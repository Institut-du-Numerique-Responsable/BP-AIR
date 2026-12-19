---
id: D1
titre: Mettre en œuvre et contrôler la conformité
description: >-
  Mettre en œuvre et contrôler la conformité numérique responsable : l'architecte passe de concepteur à coach et contrôleur des standards NR.
theme: Déploiement et valorisation
statut: brouillon
proprietaire: INR/ISIT
contributeurs: [Guillaume Gallon]
reviewers: []
version: 0.1
maj: 2026-12-19
fiches_liees: [G4, C1, D2]
---

# D1 — Mettre en œuvre et contrôler la conformité

> **Public cible.** Architectes, équipes projet, équipes d'exploitation et équipes qualité.

## Objectif

Déployer concrètement les chantiers tout en garantissant le respect des standards NR : l'architecte passe de concepteur à coach et contrôleur.

!!! tip "À retenir"
    Les dix textes demandent les mêmes livrables : un inventaire, une traçabilité et
    des preuves archivées. Construisez-les une fois et servez-les à plusieurs
    réglementations.

## Contexte et enjeux

La conformité se vérifie, elle ne se décrète pas. Des standards définis sans outillage de contrôle restent lettre morte ; un contrôle vécu comme friction est rejeté. Voir le [guide](../guide-unifie.md#23-pilier-2-urbanisation-et-architecture-en-couches).

## Le cadre réglementaire

Les textes ci-dessous encadrent votre SI. Neuf sont obligatoires, avec des échéances
datées ; le RGESN reste volontaire, mais mieux vaut l'anticiper. Ces dates
pèsent autant que les obligations : une direction arbitre et budgète un chantier daté
là où elle repousse un *nice-to-have*. La fiche [G1](G1-mandat.md) y trouve son
argument.

| Texte | Qui est concerné | Échéance | Ce que ça implique pour le SI |
|---|---|---|---|
| **AI Act**, règlement (UE) 2024/1689 | Fournisseurs et **déployeurs** de systèmes d'IA | Interdictions et obligations GPAI déjà applicables ; **application générale au 2 août 2026** ; exigences substantielles pour le haut risque annexe III repoussées au **2 décembre 2027** par l'omnibus numérique (règlement (UE) 2026/1744), annexe I au **2 août 2028** | Inventaire des systèmes d'IA, classification par niveau de risque, transparence envers les utilisateurs, traçabilité. Voir [C3](C3-ia-sobre.md) |
| **CSRD** et normes **ESRS** | Après l'omnibus, seuils **cumulatifs** : plus de 1 000 salariés **et** plus de 450 M€ de CA | Vague 1 inchangée (rapport 2025 sur l'exercice 2024) ; **vague 2 : premier rapport en 2028** sur l'exercice 2027 ; ESRS révisés obligatoires pour les exercices ouverts en 2027 | Le SI devient fournisseur de données extra-financières auditables : traçabilité des consommations, périmètre Scope 3, fraîcheur des chiffres. Voir [M2](M2-pilotage-kpi.md) |
| **[Loi REEN](https://fr.wiki.isit-europe.org/nr/Loi_REEN)** (2021-1485), art. 35 | Communes et EPCI de **plus de 50 000 habitants** | Programme de travail depuis le 1<sup>er</sup> janvier 2023 ; **stratégie numérique responsable depuis 2025** | Stratégie formalisée, publiée et pilotée, pas une intention |
| **RGESN** (ARCEP / ARCOM), prévu par l'article 25 de la loi REEN | Tout service numérique, public ou privé. **Application volontaire** : le référentiel n'est pas obligatoire au sens réglementaire | Publié en **mai 2024**. L'incitation est forte, et le GT s'attend à ce qu'il devienne réglementaire | Grille d'audit exploitable telle quelle, et **déclaration d'écoconception** à publier pour rendre la démarche visible. S'y conformer dès maintenant évite un chantier sous contrainte. Voir [C1](C1-eco-conception-services.md) |
| **European Accessibility Act**, directive (UE) 2019/882 transposée par le décret 2023-931 | **Secteur privé** : entreprises fournissant un service B2C couvert, dès 10 salariés **ou** plus de 2 M€ de CA ou de total de bilan (seules les microentreprises sous ces deux seuils sont exemptées) (e-commerce, banque, transport, télécoms, médias, livres numériques) | **Depuis le 28 juin 2025** | L'accessibilité passe d'exigence de qualité à obligation légale sanctionnée. Audit RGAA / WCAG des parcours concernés |
| **RGAA** | Secteur public et organismes délégataires | En vigueur | Déclaration d'accessibilité, plan pluriannuel, audit |
| **RGPD** | Toute organisation traitant des données personnelles | En vigueur | Durées de conservation et droit à l'effacement, le levier juridique des campagnes de purge de [C2](C2-cycle-vie-donnees.md) |
| **Data Act**, règlement (UE) 2023/2854 | Fournisseurs de services de traitement de données (cloud, SaaS) et leurs clients | Règles de changement de fournisseur applicables **depuis le 12 septembre 2025** ; plus aucuns frais de changement **à partir du 12 janvier 2027** | Clauses de réversibilité, préavis, formats d'export et plan de sortie testé. Voir [V2](V2-souverainete.md) |
| **DORA**, règlement (UE) 2022/2554 | Entités financières et leurs prestataires de services informatiques | **Depuis le 17 janvier 2025** | Registre des prestataires, stratégies de sortie documentées, tests de résilience. Voir [V2](V2-souverainete.md) et [I3](I3-resilience.md) |
| **NIS2**, directive (UE) 2022/2555 | Entités essentielles et importantes de 18 secteurs | Transposition attendue au 17 octobre 2024 ; en France, le Parlement a adopté la loi de transposition le **15 décembre 2026** ([Lexing Avocats](https://www.lexing.law/avocats/loi-de-transposition-nis-2-adoptee-les-prochaines-etapes/2026/12/15/)), promulgation et décrets à venir | Gestion des risques, notification des incidents, sécurité de la chaîne d'approvisionnement. Voir [I3](I3-resilience.md) |

!!! warning "Vérifier avant de s'engager"
    Les règlements et directives omnibus de 2025-2026 ont modifié les périmètres et
    les échéances de la CSRD et de l'AI Act, et plusieurs transpositions sont en
    cours, dont celle de NIS2 en France. Faites confirmer l'applicabilité par votre direction juridique avant
    d'inscrire une échéance dans une feuille de route.

Ces dix textes demandent au fond les mêmes livrables : un **inventaire** (des
équipements, des données, des systèmes d'IA), une **traçabilité** des mesures et des
**preuves archivées**. Construisez-les une fois et servez-les à plusieurs
réglementations, plutôt que d'ouvrir un chantier par texte.

Les fiches [V2](V2-souverainete.md) et [I3](I3-resilience.md) détaillent la mise en
œuvre du **Data Act**, de **DORA** et de **NIS2**.

## Étapes de mise en œuvre

1. Mettre à jour les **cadres de référence** (templates, catalogues de services, modèles d'architecture).
2. **Accompagner** les équipes (expertise, solutions conformes et performantes).
3. **Valider la conformité** via revues d'architecture / de code NR systématiques pour les nouveaux projets.
4. Archiver les **preuves de conformité** à chaque jalon.
5. **Tenir la cartographie des obligations** : textes applicables, périmètre du SI
   concerné, échéance, responsable. La revoir chaque année, les périmètres bougent.
6. **Mutualiser les livrables de conformité** (inventaires, traçabilité, preuves)
   entre les textes plutôt que d'ouvrir un chantier par réglementation.

## Indicateurs et objectifs

- **KPI** : % d'actions de la feuille de route démarrées ; taux de consommation du budget ; jalons atteints dans les délais ; preuves de conformité archivées par jalon ; **couverture de la cartographie réglementaire** (textes applicables identifiés et dotés d'un responsable) ; part des services concernés disposant d'une déclaration à jour (écoconception, accessibilité).
- ***OKR*** : 100 % des nouveaux projets passés en revue NR ; preuves archivées pour chaque jalon majeur.

## Pièges à éviter

- Définir des standards sans outiller le contrôle (la conformité se vérifie, elle ne se décrète pas).
- Faire du contrôle un point de friction plutôt qu'un accompagnement.
- Renvoyer la conformité réglementaire au juridique. L'AI Act et la CSRD réclament
  des inventaires et de la traçabilité, deux livrables d'architecture.
- Découvrir une échéance six mois avant, faute de cartographie tenue.
- Confondre déclaration publiée et conformité réelle : la déclaration engage.

## Outils et ressources

*🟢 = outil open source ; les outils sans pastille ne le sont pas (ou partiellement).*

> Cette sélection ne retient que les outils mobilisables sur ce chantier. Le catalogue complet de l'INR (355 ressources classées en 15 thèmes, liens vérifiés) tient la référence à jour : [**Boîte à outils du Numérique Responsable**](https://sustainableit-tools.isit-europe.org/).

| Outil / Ressource | Usage | Lien |
|---|---|---|
| 🟢 GR491 (INR) | Référentiel d'éco-conception | <https://gr491.isit-europe.org/> |
| RGESN | Contrôle de conformité | <https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/> |
| Charte IA Responsable (INR) | Cadre d'engagement IA éthique et éco-responsable, en appui de l'AI Act | <https://charter.isit-europe.org/charte-ia/?lang=fr_FR> |
| 🟢 Green Skill (INR) | Contrôle d'éco-conception outillé côté assistants IA de code | [Présentation](https://institut-du-numerique-responsable.github.io/green-skill/) · [dépôt](https://github.com/Institut-du-Numerique-Responsable/green-skill) |
| 🟢 Skill Accessibilité (INR) | Génération de la déclaration d'accessibilité RGAA au modèle officiel, preuve exigible | [Présentation](https://institut-du-numerique-responsable.github.io/claude_skill_accessibilite/) · [dépôt](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite) |
| 🟢 Green Claude (INR) | Audit RGESN/GR491 automatisé dans l'IDE : le contrôle de conformité au plus près du code | [Présentation](https://institut-du-numerique-responsable.github.io/green-claude/) · [dépôt](https://github.com/Institut-du-Numerique-Responsable/green-claude) |

## Fiches liées

- [G4 — Construire la feuille de route](G4-feuille-de-route.md)
- [C1 — Éco-concevoir les services numériques](C1-eco-conception-services.md)
- [D2 — Communiquer, valoriser et labelliser](D2-communiquer-valoriser.md)
