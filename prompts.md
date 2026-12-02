# Journal des prompts – Site vitrine Nanterre Street Cup

**Étudiante :** Shirine Chouhbane – Master Management du Sport, Université Paris Nanterre
**LLM utilisé :** Claude (Anthropic), sur claude.ai

Le site vitrine reprend l'événement de mon projet précédent (projet n° 3, site de présentation d'un événement), que j'ai transformé en site orienté prospects.

## Étape 1 – Choix de l'événement (projet précédent)

**Prompt 1** – j'ai envoyé l'énoncé du projet n° 3 avec :
> « tu peux m'aider »

**Ce que la réponse a apporté :** un premier site complet de 5 pages sur une course à pied fictive, avec un fichier CSS séparé et des illustrations.
**Ce que j'ai corrigé :** l'événement ne me correspondait pas, j'ai demandé à le changer.

**Prompt 2**
> « oui un autre événement stp un tournoi de street football avec des célébrités »

**Ce que la réponse a apporté :** le concept de la Nanterre Street Cup (3 contre 3 en cage, 3 catégories, match contre des célébrités, projet solidaire).
**Ce que j'ai corrigé :** l'IA n'a cité aucune vraie célébrité pour ne pas inventer de participations ; j'ai gardé des « parrains et marraines » annoncés plus tard.

## Étape 2 – Mise en ligne et images

**Prompt 3**
> « comment je peux supprimer et changer d'image sur mon site github stp pcq les images que tu m'as fourni ne s'affiche pas donc j'en ai choisis 2 autres »

**Ce que la réponse a apporté :** la marche à suivre sur GitHub (ajouter, supprimer une image, changer le chemin dans le HTML) et la cause probable : le dossier `images` n'avait pas été envoyé.
**Ce que j'ai corrigé :** j'ai remplacé des images et vérifié les chemins page par page.

## Étape 3 – Site vitrine et stratégie marketing

**Prompt 4** – j'ai envoyé l'énoncé du TP site vitrine avec :
> « est-ce que tu peux me faire ça maintenant », en choisissant de garder la Nanterre Street Cup.

**Ce que la réponse a apporté :** les 6 pages (accueil, tournoi, offres, FAQ, informations, formulaire), une feuille `css/style.css` adaptée au mobile, la page Informations avec les 8 rubriques, et la liste des questions du Google Forms.
**Ce que j'ai dû vérifier et corriger :**
- les chiffres (3 000 visiteurs, 4 % de conversion, budget de 515 €, tarifs) sont des estimations pour un projet fictif : je les ai relus et ajustés ;
- l'adresse e-mail et le compte Instagram sont fictifs, c'est indiqué sur le site ;
- j'ai créé le Google Forms moi-même et remplacé `LIEN_GOOGLE_FORMS` par mon vrai lien ;
- j'ai remplacé deux illustrations de l'IA par deux photos libres de droits choisies sur Unsplash : un ballon pour l'accueil et les tours Aillaud de Nanterre pour ancrer le tournoi dans la ville ;
- `index.html` : j'ai changé la durée des matchs, 2 × 8 minutes au lieu de 2 × 5, pour que chaque équipe joue plus longtemps ;
- `offres.html` : j'ai baissé le tarif de la catégorie Open à 20 € par équipe (10 € pour une équipe étudiante) pour le rendre plus accessible, et reformulé la phrase d'introduction ;
- `informations.html` : j'ai adapté les personas pour les rendre plus proches du terrain (Wassim, 20 ans, étudiant en licence d'économie ; Karim, 35 ans, gérant d'un magasin d'équipement de sport et sponsor d'un club de Nanterre) ;
- `apropos.html` : j'ai réécrit ma présentation avec mes propres mots, en mettant en avant ma passion pour le football.

**Prompt 5**
> « tu peux modifier et mettre les images la à la place ? » (en envoyant deux photos choisies sur Unsplash)

**Ce que la réponse a apporté :** les photos ont été placées sur l'accueil et sur la page Le tournoi, réduites en poids, recadrées et accompagnées d'un texte alternatif. Les crédits ont été ajoutés.
**Ce que j'ai vérifié :** l'affichage des photos sur ordinateur et sur téléphone, et la licence Unsplash.

## Crédits des images

| Image | Source | Licence |
|---|---|---|
| `images/ballon-pied.jpg` (accueil) | Photo de Connor Coyne sur Unsplash, choisie par moi | Licence Unsplash (utilisation gratuite) |
| `images/tours-nanterre.jpg` (page Le tournoi) | Photo de marsumilae sur Unsplash, choisie par moi | Licence Unsplash (utilisation gratuite) |
| `images/ballon.svg`, `images/trophee.svg` | Illustrations vectorielles générées par Claude (code SVG) | Libre de droits (création originale de l'IA) |
