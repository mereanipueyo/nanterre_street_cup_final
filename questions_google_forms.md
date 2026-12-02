# Questions à créer dans le Google Forms – Nanterre Street Cup

**Titre du formulaire :** Nanterre Street Cup 2027 – Inscription et contact

**Description :** Inscrivez votre équipe, devenez partenaire ou posez-nous une question. Réponse sous 48 heures. Tournoi le samedi 12 juin 2027 au Parc André-Malraux, Nanterre.

| N° | Question | Type de réponse | Obligatoire |
|---|---|---|---|
| 1 | Prénom et nom | Réponse courte | Oui |
| 2 | Adresse e-mail | Réponse courte (validation : e-mail) | Oui |
| 3 | Téléphone | Réponse courte | Non |
| 4 | Vous êtes… | Choix multiples : Capitaine d'une équipe / Entreprise ou commerce / Club ou association / Spectateur ou autre | Oui |
| 5 | Tranche d'âge | Choix multiples : 12-15 ans / 16-17 ans / 18-25 ans / 26-40 ans / Plus de 40 ans | Oui |
| 6 | Ville | Réponse courte | Oui |
| 7 | Votre demande | Choix multiples : Inscrire une équipe / Recevoir le dossier partenaire / Poser une question | Oui |
| 8 | Catégorie souhaitée (équipes uniquement) | Choix multiples : Jeunes (12-15 ans) / Open (16 ans et plus) / Féminine (14 ans et plus) / Pas encore décidé | Non |
| 9 | Combien de joueurs avez-vous déjà ? | Choix multiples : 1 ou 2 / 3 / 4 ou 5 | Non |
| 10 | Comment avez-vous connu le tournoi ? | Choix multiples : Instagram / TikTok / Recherche Google / Flyer ou affiche / Club ou association / Bouche-à-oreille / Autre | Oui |
| 11 | Comment préférez-vous être recontacté ? | Choix multiples : E-mail / Téléphone / WhatsApp | Oui |
| 12 | Consentement | Cases à cocher : « J'accepte que mes données soient utilisées pour traiter ma demande (conservées jusqu'au 31/12/2027) » (obligatoire) et « Je veux recevoir la newsletter du tournoi » (facultatif) | Oui |

Les questions 8 et 9 servent à qualifier le lead : une équipe déjà complète (3 joueurs ou plus) avec une catégorie choisie est un lead chaud.

## Réglages à faire

1. **Paramètres → Réponses :** ne pas cocher « Limiter à 1 réponse » (sinon il faut un compte Google pour répondre).
2. **Paramètres → Présentation → Message de confirmation :** « Merci ! Votre demande est bien reçue. Nous vous répondons sous 48 heures. À très vite sur le terrain ! »
3. **Onglet Réponses → icône Google Sheets :** créer la feuille de suivi des leads, puis y ajouter une colonne « Statut » (chaud / tiède / froid / confirmé).
4. **Bouton Envoyer → icône lien → Raccourcir l'URL :** copier le lien.
5. Dans `formulaire.html`, remplacer `LIEN_GOOGLE_FORMS` par ce lien.
6. Tester le lien dans une fenêtre de navigation privée : le formulaire doit s'ouvrir sans demander de connexion.
