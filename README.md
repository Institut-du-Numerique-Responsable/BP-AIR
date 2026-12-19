# BP-AIR : fiches de bonnes pratiques pour des architectures informatiques responsables

[![Site : en ligne](https://img.shields.io/badge/site-en%20ligne-007c98?style=flat&logo=materialformkdocs&logoColor=white)](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/)
[![Version publiée](https://img.shields.io/github/v/release/Institut-du-Numerique-Responsable/architecture-informatique-responsable?style=flat&label=version&color=2b3a4a)](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable/releases)
[![Contenu : un guide et 20 fiches](https://img.shields.io/badge/contenu-guide%20%2B%2020%20fiches-2b3a4a?style=flat)](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/#les-fiches-par-theme)
[![Licence : CC BY-SA 4.0](https://img.shields.io/badge/licence-CC%20BY--SA%204.0-5f6b7a?style=flat&logo=creativecommons&logoColor=white)](LICENSE)

[![État du déploiement](https://img.shields.io/github/actions/workflow/status/Institut-du-Numerique-Responsable/architecture-informatique-responsable/deploy.yml?branch=main&style=flat&label=d%C3%A9ploiement)](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable/actions/workflows/deploy.yml)
[![État des liens externes](https://img.shields.io/github/actions/workflow/status/Institut-du-Numerique-Responsable/architecture-informatique-responsable/liens.yml?style=flat&label=liens%20externes)](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable/actions/workflows/liens.yml)
[![Dernière mise à jour](https://img.shields.io/github/last-commit/Institut-du-Numerique-Responsable/architecture-informatique-responsable/main?style=flat&label=derni%C3%A8re%20mise%20%C3%A0%20jour&color=5f6b7a)](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable/commits/main)
[![Contributions bienvenues](https://img.shields.io/badge/contributions-bienvenues-007c98?style=flat)](CONTRIBUTING.md)

[![Architecture informatique responsable : guide et 20 fiches de bonnes pratiques du groupe de travail AIR, réparties en six thèmes](docs/assets/img/og-bp-air.png)](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/)

**AIR** signifie **Architecture Informatique Responsable**, et BP-AIR rassemble les bonnes pratiques de cette démarche. Le **Groupe de Travail AIR** de l'Institut du Numérique Responsable (INR / ISIT) écrit ici, à plusieurs, un guide et 20 fiches de bonnes pratiques pour concevoir et piloter un système d'information responsable. Chaque modification validée met le site à jour en 30 secondes environ.

**Lire le guide :** <https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/>

**Vocabulaire :** le [Wiki du Numérique Responsable](https://fr.wiki.isit-europe.org/nr/Accueil) de l'INR définit les termes du domaine, comme le [numérique responsable](https://fr.wiki.isit-europe.org/nr/Num%C3%A9rique_Responsable), l'[écoconception](https://fr.wiki.isit-europe.org/nr/Ecoconception), la [sobriété numérique](https://fr.wiki.isit-europe.org/nr/Sobri%C3%A9t%C3%A9_Num%C3%A9rique) ou la [règle des 3U](https://fr.wiki.isit-europe.org/nr/3U). Le [glossaire du guide](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/guide-unifie/#5-glossaire) y renvoie terme par terme.

## Sommaire

- [Le contenu](#le-contenu)
- [Contribuer](#contribuer)
- [Fonctionnement de la publication](#fonctionnement-de-la-publication)
- [Structure du dépôt](#structure-du-dépôt)
- [Référencement](#référencement)
- [Citer ce travail](#citer-ce-travail)
- [Licence](#licence)

## Le contenu

Le [guide](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/guide-unifie/) pose les fondations : six piliers, l'équation de Kaya appliquée au SI, une matrice de synthèse, une boîte à outils et un glossaire. Les fiches décrivent ensuite les chantiers, un par un.

| Thème | Fiches |
|---|---|
| **Gouvernance et stratégie** | [G1 Mandat](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/G1-mandat/) · [G2 Parties prenantes](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/G2-parties-prenantes/) · [G3 Objectifs et ODD](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/G3-objectifs-odd/) · [G4 Feuille de route](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/G4-feuille-de-route/) |
| **Mesure et diagnostic** | [M1 Diagnostic](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/M1-diagnostic/) · [M2 Pilotage et KPI](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/M2-pilotage-kpi/) |
| **Conception sobre** | [C1 Éco-conception des services](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C1-eco-conception-services/) · [C2 Cycle de vie des données](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C2-cycle-vie-donnees/) · [C3 IA sobre](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C3-ia-sobre/) · [C4 Dette d'intégration](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C4-dette-integration/) · [C5 Accessibilité](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C5-accessibilite/) · [C6 Agents autonomes](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C6-agents-autonomes/) (nouveauté 2027) · [C7 Applications créées par prompt](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/C7-applications-par-prompt/) (nouveauté 2027) |
| **Infrastructure et matériel** | [I1 Infrastructures et environnements](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/I1-infrastructures/) · [I2 Achats responsables](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/I2-achats-responsables/) · [I3 Résilience et sobriété](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/I3-resilience/) |
| **Chaîne de valeur** | [V1 Maturité des parties prenantes](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/V1-maturite-parties-prenantes/) · [V2 Souveraineté et réversibilité](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/V2-souverainete/) |
| **Déploiement et valorisation** | [D1 Conformité](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/D1-conformite/) · [D2 Communiquer et valoriser](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/fiches/D2-communiquer-valoriser/) |

Les 20 fiches portent aujourd'hui le statut `brouillon` : le GT les publie en transparence avant leur validation, et le site l'indique par un bandeau en tête de page.

## Contribuer

Vous écrivez du Markdown dans votre navigateur, sans rien installer :

1. Ouvrez une fiche dans [`docs/fiches/`](docs/fiches/) et cliquez sur le crayon (« Edit this file »).
2. Modifiez le texte en gardant les sections du modèle.
3. Cliquez sur « Commit changes », puis choisissez « Create a new branch and start a pull request ».
4. Un autre membre du GT relit et approuve votre proposition.
5. Après la fusion, le site se met à jour seul.

Le guide [CONTRIBUTING.md](CONTRIBUTING.md) détaille la suite : créer une fiche, remplir son entête, ajouter un schéma, travailler en local avec Git, ou contribuer sans Git.

Pour signaler une erreur sans la corriger vous-même, [ouvrez un ticket](https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable/issues/new/choose).

## Fonctionnement de la publication

```mermaid
flowchart LR
    A["Vous modifiez une fiche<br>(Markdown)"] --> B["Pull request<br>relue par un membre"]
    B --> C["Fusion dans main"]
    C --> D["GitHub Actions construit le site,<br>GitHub Pages le publie"]
```

| Brique | Rôle |
|---|---|
| **Markdown** (`docs/`) | Le contenu écrit par le GT, seule source du site. |
| **MkDocs** et le thème **Material** | Transforment le Markdown en site : menu, recherche, thème clair ou sombre. |
| **`mkdocs.yml`** | Règle le titre, la navigation par thème et les options. |
| **GitHub Actions** (`deploy.yml`) | Construit le site à chaque pull request, puis le déploie à chaque fusion dans `main`. |
| **GitHub Pages** | Héberge le site public. |

La branche `main` est protégée : toute modification passe par une pull request, et un autre membre doit l'approuver avant la fusion. La vérification `build` lance `mkdocs build --strict` sur chaque pull request et signale les liens internes cassés.

Un second automate, `liens.yml`, teste les liens externes le 1<sup>er</sup> de chaque mois et ouvre un ticket s'il en trouve un mort.

## Structure du dépôt

```
architecture-informatique-responsable/
├── docs/                         # tout le contenu du site
│   ├── index.md                  # page d'accueil
│   ├── guide-unifie.md           # le guide : fondations, matrice, outils, glossaire
│   ├── contributeurs.md          # autrices, auteurs et intervenants du GT
│   ├── fiches/                   # une fiche par fichier, de G1 à D2
│   ├── assets/
│   │   ├── img/                  # schémas (SVG), images (WebP), logos, image de partage
│   │   └── extra.css             # styles du site
│   ├── robots.txt                # consignes aux robots d'indexation
│   ├── eb88…d2.txt               # clé IndexNow (ne pas supprimer)
│   └── google0e77…04a.html       # validation Google Search Console (ne pas supprimer)
├── overrides/                    # surcharges du thème
│   ├── main.html                 # bandeau de statut, balises de partage, JSON-LD
│   └── partials/copyright.html   # pied de page et logos
├── hooks/llms.py                 # génère llms.txt et llms-full.txt à la construction
├── outils/image-partage/         # source HTML de l'image de partage
├── TEMPLATE-fiche.md             # modèle à copier pour créer une fiche
├── mkdocs.yml                    # configuration et navigation
├── requirements.txt              # dépendances Python, versions figées
├── CONTRIBUTING.md               # guide de contribution
├── SECURITY.md                   # signalement d'une vulnérabilité
├── CITATION.cff                  # métadonnées de citation
├── LICENSE                       # CC BY-SA 4.0
└── .github/
    ├── workflows/deploy.yml      # construction et déploiement
    ├── workflows/liens.yml       # contrôle mensuel des liens externes
    ├── CODEOWNERS                # relecteurs par défaut
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/fiche.md
```

## Référencement

Le contenu est sous licence CC BY-SA, qui impose de citer l'INR. Le site aide donc les moteurs de recherche et les assistants IA à le trouver et à l'attribuer.

| Dispositif | Emplacement | Rôle |
|---|---|---|
| Description de chaque page | `description:` dans l'entête | Donne à chaque page son propre résumé dans les résultats de recherche. |
| Open Graph et Twitter Card | `overrides/main.html` | Affichent un aperçu au partage d'un lien. L'image est `docs/assets/img/og-bp-air.png`. |
| JSON-LD schema.org | `overrides/main.html` | Déclare l'INR comme éditeur, et chaque fiche comme `TechArticle` avec sa licence et sa date. |
| `llms.txt` et `llms-full.txt` | générés par `hooks/llms.py` | Fournissent aux assistants IA un index et le texte complet, au format [llmstxt.org](https://llmstxt.org). |
| `sitemap.xml` | généré par MkDocs | Liste les 23 pages du site. Il est déclaré dans Google Search Console. |
| IndexNow | clé dans `docs/` | Signale les pages modifiées à Bing et aux moteurs partenaires. |
| `CITATION.cff` | racine du dépôt | Fournit la citation que GitHub affiche dans « Cite this repository ». |

En créant une fiche, vous n'avez qu'un champ à remplir pour le référencement : `description:`, une phrase de 150 à 160 caractères. MkDocs génère le reste à chaque construction.

Le fichier `docs/robots.txt` est publié sous `/architecture-informatique-responsable/robots.txt`. Les robots ne lisent ce fichier qu'à la racine d'un domaine : sur GitHub Pages, il sert de déclaration d'intention et n'a pas d'effet technique.

## Citer ce travail

GitHub propose la citation dans le menu « Cite this repository », à partir de [`CITATION.cff`](CITATION.cff). En texte :

> Institut du Numérique Responsable, Groupe de Travail AIR. *BP-AIR : bonnes pratiques pour des architectures informatiques responsables*, version 1.1.0, 2026. <https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/>

La page [Contributeurs](https://institut-du-numerique-responsable.github.io/architecture-informatique-responsable/contributeurs/) nomme les personnes qui ont écrit et relu ces contenus.

## Licence

Le contenu du dépôt (guide, fiches, schémas) est publié sous licence [Creative Commons Attribution, Partage dans les mêmes conditions 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.fr).

Vous pouvez le partager et l'adapter, y compris pour un usage commercial, à deux conditions :

- **Attribution** : créditez « Institut du Numérique Responsable / ISIT, Groupe de Travail AIR » et indiquez vos modifications.
- **Partage dans les mêmes conditions** : diffusez toute œuvre dérivée sous la même licence.

Le contenu dérive de publications INR/ISIT déjà sous CC BY-SA 4.0, et cette licence s'étend aux travaux dérivés. En contribuant, vous acceptez de diffuser votre contribution sous cette licence.

---

*Ce contenu fusionne le Livre Blanc AIR (INR, 2024), le Guide des Bonnes Pratiques AIR (2026) et le Guide d'évaluation de la maturité NR des parties prenantes (INR/ISIT, 2024).*
