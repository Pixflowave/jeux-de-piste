# Jeux de piste

Jeux et exercices pour moniteurs de ski, classés par étape de progression :
échauffement, chasse-neige tournant, traversée, ski parallèle, virage court, carving.

Page en ligne : https://pixflowave.github.io/jeux-de-piste/

## Contenu

Le contenu vient d'une fiche « idées de cours » rédigée par des moniteurs.
Les jeux marqués « à valider » sont des propositions ou des interprétations,
en attente de relecture par l'équipe. Chaque école a ses variantes.

## Le tableur des moniteurs

Les moniteurs mettent les jeux à jour dans un **tableur Google**, sans toucher au code.
La page lit le tableur à chaque ouverture. Sans réseau, elle affiche la dernière copie
reçue, ou à défaut les jeux écrits dans `index.html` (tableau `G`).

Le tableur a deux onglets :

- **Jeux** : Étape · Jeu · Objectif · Déroulé · Validé.
- **À retenir** : Étape · À retenir (une ligne par conseil).

Les colonnes sont reconnues par leur titre : on peut les déplacer, pas les renommer.
L'étape se choisit dans la liste déroulante. Une étape mal écrite range le jeu dans « Autres ».
Une ligne sans nom de jeu est ignorée. Pour supprimer un jeu, supprimer sa ligne.

### Mise en place (une seule fois)

1. Dans Google Drive : **Nouveau › Importer un fichier**, choisir `tableur/jeux-de-piste.xlsx`,
   puis l'ouvrir avec Google Sheets et **Fichier › Enregistrer au format Google Sheets**.
2. **Fichier › Partager › Publier sur le Web** : choisir l'onglet **Jeux**, le format
   **Valeurs séparées par des virgules (.csv)**, cliquer sur **Publier** et copier le lien.
   Recommencer pour l'onglet **À retenir**.
3. Coller les deux liens au début du script dans `index.html` :
   ```js
   const TABLEUR={
    jeux:'https://docs.google.com/spreadsheets/d/e/…/pub?gid=0&single=true&output=csv',
    retenir:'https://docs.google.com/spreadsheets/d/e/…/pub?gid=…&single=true&output=csv'
   };
   ```
   puis commiter et pousser : GitHub Pages republie en une minute ou deux.
4. **Partager** le tableur (bouton Partager) avec les moniteurs, en « Éditeur ».

Une modification du tableur apparaît sur la page **après environ 5 minutes**
(délai de Google pour la version publiée). L'historique des versions
(**Fichier › Historique des versions**) permet de revenir en arrière.

### Proposer et valider un jeu

Un moniteur ajoute une ligne et laisse **Validé** vide : le jeu apparaît tout de suite
dans l'appli avec l'étiquette « à valider ». Quand l'équipe l'a relu, elle écrit `oui`
dans **Validé** et l'étiquette disparaît.

Pour recevoir un mail à chaque modification : dans le tableur,
**Outils › Paramètres de notification › Modifier les notifications**, puis
« Chaque fois qu'une modification est apportée » (ou un résumé par jour).
Chacun le règle pour soi ; il faut un compte Google.

Attention : le lien publié est public, comme la page. N'écrire dans le tableur
que ce qui peut être lu par tout le monde.

`tableur/jeux.csv` et `tableur/a-retenir.csv` sont les mêmes données en texte, pour garder une trace dans le dépôt.

## Contribuer

Pour ajouter ou corriger un jeu : demander l'accès au tableur à l'école, ou ouvrir une *issue*.
