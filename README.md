# Portfolio BTS SIO SISR – Islam Berrebiha

Portfolio professionnel réalisé pour la 2e année de BTS SIO, option SISR (lycée Marie Curie, Marseille).

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | Le site complet : structure, styles et scripts dans un seul fichier |
| `CV-Islam_Berrebiha.pdf` | Le CV téléchargeable depuis le site |
| `README.md` | Ce fichier : organisation et déploiement |

Les deux premiers fichiers doivent rester dans le même dossier, sinon le bouton de téléchargement du CV ne fonctionne plus.

Pour ajouter des captures d'écran (tableau de bord Feedly, console OCS, tests DHCP…), créer un dossier `img/` à côté de `index.html` et y placer les images.

## Rubriques

Accueil, profil et projet professionnel, compétences (niveaux justifiés), outils, trois fiches projets, expérience en stage, veille technologique (sources, flux RSS, articles analysés), réseaux professionnels, bilan, contact.

## Technologies

- HTML, CSS et JavaScript, sans framework ni base de données.
- Polices chargées depuis Google Fonts.
- Flux RSS de la veille lus en direct via le service rss2json.com (aucune clé nécessaire).
- Formulaire de contact : ouvre la messagerie du visiteur avec un message prérempli (pas de serveur d'envoi).

## Déploiement sur GitHub Pages

1. Créer un dépôt public, par exemple `portfolio`.
2. Y envoyer `index.html`, `CV-Islam_Berrebiha.pdf` et `README.md` (bouton « Add file » puis « Upload files »).
3. Dans le dépôt : Settings > Pages > Source « Deploy from a branch », branche `main`, dossier `/ (root)`, puis Save.
4. Le site est en ligne après une ou deux minutes à l'adresse `https://<pseudo>.github.io/portfolio/`.

Sur GitHub Pages, la carte GitHub de la rubrique « Réseaux professionnels » pointe automatiquement vers le profil du pseudo présent dans l'adresse.

## Sécurité et confidentialité

Aucun mot de passe, aucune clé, aucune adresse IP publique ni information interne du lieu de stage n'est publié. Les adresses visibles dans les extraits de configuration sont celles de maquettes privées.

## Sauvegarde

Garder une copie locale du dossier ; l'historique du dépôt GitHub sert aussi de sauvegarde versionnée.
