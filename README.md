# Le Cercle des jeux — version 1.11.1

Dix-neuf jeux de réflexion en français, répartis en cinq catégories. Les niveaux solo fonctionnent hors ligne. Les classements des défis quotidiens et des niveaux solo sont consultables sans compte.

## Version 1.11.1

- L’application Microsoft Store utilise Microsoft Edge WebView2 et reprend le rendu, les menus et les interactions du navigateur.
- La mise à jour reprend les données locales de la version Windows précédente.

## Version 1.11.0

- Huit nouveaux jeux : Grille binaire, Calcul cible, Code secret, Lumières, Les Tours, Chemin des cases, L’Intrus et Chaîne de mots.
- Un accueil animé avec cinq catégories, des filtres et de petites vignettes carrées affichées en entier.
- Les accès Jeux, Classements et Mes résultats sont dans l’en-tête. Les visiteurs peuvent consulter les classements sans compte.

## Version 1.10.0

- Kakuro : remplissez les grilles pour obtenir les sommes indiquées, sans répéter de chiffre dans une suite.
- Anagrammes : retrouvez plusieurs mots français à l’aide de leurs lettres mélangées et de leurs définitions.
- Les deux jeux rejoignent le défi de la semaine et proposent trois difficultés, les indices et la reprise de partie.

## Version 1.9.0

- Deux accès sur l’accueil pour créer un compte ou se connecter par code e-mail.
- Classements quotidiens et solo consultables sans compte, avec un accès à l’inscription pour y participer.
- Coins arrondis sur les vignettes carrées de l’accueil.

## Version 1.8.1

- Les neuf vignettes et l’illustration principale sont composées au format carré et affichées en entier dans l’accueil compact.

## Version 1.8.0

- Nonogramme : déduisez les cases pleines des indices en marge pour révéler un dessin.
- Les Ponts : connectez les îles en respectant le nombre de ponts indiqué sur chacune.
- Les deux jeux rejoignent le défi de la semaine. L’accueil utilise des cartes plus courtes et des vignettes carrées.

## Version 1.7.0

- Taquin : rangez les tuiles en les faisant glisser vers la case vide.
- Démineur : découvrez les cases sûres et posez des drapeaux pour marquer les mines présumées.
- Les deux jeux rejoignent le défi de la semaine et proposent trois difficultés, le mode détente, des indices et la reprise de partie.

## Version 1.6.0

- Un défi hebdomadaire hors ligne propose une grille de chaque jeu et conserve la progression sur l’appareil.
- Le mode détente permet de jouer sans chronomètre ni envoi de score au classement solo.
- Les sauvegardes exportées incluent la progression du défi hebdomadaire.

## Version 1.5.0

- Les classements solo sont organisés par jeu et par difficulté, avec une vue par pays ou mondiale.
- Les trophées peuvent être comparés par total ou par niveau (bronze, argent, or, diamant) ; leur partage public reste facultatif.
- Les scores et trophées du compte sont conservés dans MySQL. Le paquet source contient la migration et un guide phpMyAdmin.
- Les mots fléchés utilisent maintenant des définitions dans la grille, séparées des mots croisés.

## Télécharger

- [EXE d’essai Windows x64 et fichiers nécessaires](https://github.com/loictinant/Le-Cercle-Des-Jeux/releases/tag/v1.5.0-essai)
- [Sources de la version 1.10.0](LeCercleDesJeux-GitHubSource-v1.10.0.zip)
- [Sources de la version 1.8.1](LeCercleDesJeux-GitHubSource-v1.8.1.zip)
- [Sources de la version 1.8.0](LeCercleDesJeux-GitHubSource-v1.8.0.zip)
- [Sources de la version 1.7.0](LeCercleDesJeux-GitHubSource-v1.7.0.zip)
- [Sources de la version 1.6.0](LeCercleDesJeux-GitHubSource-v1.6.0.zip)
- [Sources Windows, Android, API PHP/MySQL et guide de base de données](LeCercleDesJeux-GitHubSource-v1.5.0.zip)
- [Toutes les versions et captures d’écran](https://github.com/loictinant/Le-Cercle-Des-Jeux/releases)

[Le Cercle des jeux sur le Microsoft Store](https://apps.microsoft.com/detail/9PC52PMZT5VX)

Pour activer les classements de la version 1.5.0, la base MySQL et l’API PHP doivent aussi être mises à jour. Le détail se trouve dans `server/mysql-api/README.md` et `server/mysql-api/GUIDE-ACCES-BASE-MYSQL.md`. Les identifiants MySQL et les clés de signature ne sont pas inclus dans les sources publiques.
