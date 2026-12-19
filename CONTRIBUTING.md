# Contribuer aux fiches AIR

Vous écrivez du Markdown, et le site se construit seul : vous n'avez ni outil à installer ni mise en page à régler.

- [Modifier une fiche dans le navigateur](#modifier-une-fiche-dans-le-navigateur)
- [Créer une fiche](#créer-une-fiche)
- [Remplir l'entête d'une fiche](#remplir-lentête-dune-fiche)
- [Règles d'écriture](#règles-décriture)
- [Encarts « À retenir » et « Point de vigilance »](#encarts-à-retenir-et-point-de-vigilance)
- [Ajouter une image ou un schéma](#ajouter-une-image-ou-un-schéma)
- [Relecture et fusion](#relecture-et-fusion)
- [Travailler en local avec Git](#travailler-en-local-avec-git)
- [Contribuer sans Git](#contribuer-sans-git)

## Modifier une fiche dans le navigateur

1. Ouvrez le fichier de la fiche dans [`docs/fiches/`](docs/fiches/), par exemple `C1-eco-conception-services.md`.
2. Cliquez sur le crayon (« Edit this file »). Depuis la page d'accueil du dépôt, la touche `.` ouvre un éditeur plus complet, `github.dev`.
3. Modifiez le texte en gardant les sections du modèle : Objectif, Contexte et enjeux, Étapes de mise en œuvre, Indicateurs et objectifs, Pièges à éviter, Outils et ressources, Fiches liées.
4. Cliquez sur « Commit changes », choisissez « Create a new branch and start a pull request », puis donnez un nom parlant à la branche, par exemple `correction-C1-liens`.
5. Décrivez votre changement et cliquez sur « Create pull request ».
6. Demandez une relecture dans le champ « Reviewers ».

## Créer une fiche

1. Copiez [`TEMPLATE-fiche.md`](TEMPLATE-fiche.md) dans `docs/fiches/`, sous le nom `CODE-titre-court.md` (par exemple `G5-formation.md`).
2. Remplissez l'entête, décrit ci-dessous.
3. Ajoutez la fiche dans `mkdocs.yml`, sous son thème, et dans le tableau de `docs/index.md`.
4. Mettez à jour le nombre de fiches là où il apparaît : le README, la section « Par où commencer » du guide et l'image de partage ([`outils/image-partage/`](outils/image-partage/)).
5. Ouvrez une pull request.

## Remplir l'entête d'une fiche

Chaque fiche commence par un bloc entre deux lignes `---` :

```yaml
---
id: C1
titre: Éco-concevoir les services numériques
description: >-
  Une phrase de 150 à 160 caractères qui résume la fiche.
theme: Conception sobre
statut: brouillon            # brouillon, en-revue ou validé
proprietaire: INR/ISIT       # entité qui détient la fiche
contributeurs: [Prénom Nom]  # personnes qui rédigent
reviewers: []                # personnes qui relisent
version: 0.1
maj: 2026-12-19              # date de la dernière modification
nouveaute: 2027              # facultatif : affiche l'étiquette « Nouveauté 2027 »
fiches_liees: [C2, M1, D1]
---
```

- **`description`** sert de résumé dans les moteurs de recherche, à l'aperçu d'un lien partagé et pour les assistants IA.
- **`theme`** prend l'une des six valeurs du site : Gouvernance et stratégie, Mesure et diagnostic, Conception sobre, Infrastructure et matériel, Chaîne de valeur, Déploiement et valorisation.
- **`statut`** affiche un bandeau sur le site : « Brouillon » pour `brouillon`, « En relecture » pour `en-revue`, aucun bandeau pour `validé`.
- **`contributeurs`** : ajoutez votre nom dès que vous travaillez sur une fiche. Les autres membres voient ainsi qui s'en occupe.
- **`maj`** : mettez la date du jour à chaque modification du contenu.
- **`nouveaute`** : facultatif. Indiquez l'année d'arrivée d'une fiche pour afficher l'étiquette « Nouveauté » en tête de page. Retirez le champ l'année suivante.

Passez `statut` à `en-revue` quand la fiche est prête, puis à `validé` quand le GT l'a approuvée. Avant de la valider, supprimez la section « Notes de coédition » en bas de fiche.

## Règles d'écriture

- Vous écrivez pour des **architectes SI** et des **spécialistes du numérique responsable**. Donnez des actions concrètes.
- Placez la source à côté de chaque chiffre : l'organisme, l'année et un lien vers le document. Signalez un ordre de grandeur ancien ou tiré d'une étude d'éditeur.
- Reliez les fiches entre elles par des liens relatifs : `[C2](C2-cycle-vie-donnees.md)`.
- Marquez d'une pastille 🟢 les outils open source, et laissez les autres sans pastille.
- Le dépôt est public : n'y mettez ni secret, ni jeton, ni donnée interne d'une entreprise.

## Encarts « À retenir » et « Point de vigilance »

Chaque fiche porte deux encarts, que le lecteur pressé lit en premier :

- **À retenir**, après l'objectif : l'idée à garder si on ne lit que cet encart.
- **Point de vigilance**, avant les étapes : l'erreur fréquente, la limite d'un chiffre ou la règle à vérifier.

```markdown
!!! tip "À retenir"
    Une ou deux phrases, indentées de quatre espaces.

!!! warning "Point de vigilance"
    Une ou deux phrases, indentées de quatre espaces.
```

Gardez-les courts, et n'y mettez aucun chiffre absent du reste de la fiche.

## Ajouter une image ou un schéma

1. Déposez le fichier dans `docs/assets/img/`, avec un nom explicite. Utilisez le **SVG** pour un schéma et le **WebP** pour une image : `cwebp -q 82 schema.png -o schema.webp`.
2. Insérez-le avec une légende. Le site ajoute le zoom au clic.

   ```markdown
   <figure markdown>
     ![Texte alternatif qui décrit l'image](../assets/img/mon-schema.webp)
     <figcaption>Légende affichée sous l'image.</figcaption>
   </figure>
   ```

   Le chemin est `assets/img/...` depuis `index.md` et `guide-unifie.md`, et `../assets/img/...` depuis une fiche.
3. Rédigez le texte alternatif : un lecteur d'écran le lit à la place de l'image.
4. Citez la source si l'image vient d'ailleurs. Les schémas des publications INR/ISIT sont sous licence CC BY-SA 4.0, comme le reste du dépôt.

## Relecture et fusion

```
brouillon  →  pull request  →  relecture  →  fusion  →  site mis à jour
```

- La branche `main` est protégée : personne n'y pousse directement.
- Un autre membre du GT doit approuver la pull request avant la fusion.
- La vérification `build` construit le site en mode strict sur chaque pull request. Attendez qu'elle passe au vert : elle signale un lien interne cassé ou une navigation invalide.
- Traitez un seul sujet par pull request, par exemple une fiche ou une correction ciblée. La relecture va plus vite.
- Répondez aux remarques en poussant de nouveaux commits sur la même branche : la pull request se met à jour seule.

Le site se met à jour environ 30 secondes après la fusion. L'onglet **Actions** du dépôt montre l'état du déploiement.

## Travailler en local avec Git

Cette méthode convient aux contributions qui touchent plusieurs fichiers.

```bash
git clone https://github.com/Institut-du-Numerique-Responsable/architecture-informatique-responsable.git
cd architecture-informatique-responsable
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve                       # aperçu sur http://127.0.0.1:8000
```

`mkdocs serve` recharge la page à chaque enregistrement. Avant de proposer votre travail, lancez `mkdocs build --strict` : c'est le contrôle que GitHub appliquera.

```bash
git switch -c ma-contribution
git add -A && git commit -m "Décrit le changement"
git push -u origin ma-contribution
gh pr create --fill                # ou ouvrez la pull request sur GitHub
```

## Contribuer sans Git

Les règles de sécurité de votre entreprise bloquent GitHub, ou Git vous gêne ? Rédigez votre brouillon dans [HackMD](https://hackmd.io), qui permet d'écrire du Markdown à plusieurs et de le commenter. Un membre du GT reporte ensuite le contenu validé dans le dépôt par une pull request.
