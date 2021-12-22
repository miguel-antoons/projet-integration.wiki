# Bonnes Pratiques

## GitHub

* Chaque commit est décrit par un titre, suivie d'une ligne blanche et se termine par une description de ce qui a été changé et pourquoi ce changement était nécessaire.
* Les merges directs vers la branche develop sont exclusivement utilisés pour les hotfix. Toute autre ajout devra se faire à l'aide d'une pull request.
* Avant de créer une pull request, on s'assure de faire un rebase de la branche 'develop' sur note 'feature_branch' afin d'éviter les conflits lors de l'acceptation de la pull request.

## Codage

* On utilise un linter afin d'écrire du code propre (flake8 pour Python, linter intégré à Android Studio pour Kotlin).
* On essaye de ne pas dépasser les 125 caractères par ligne de code.
* On commente le code afin qu'il soit compréhensible par les autres membres du projet.
* Pour tout élément design, on respecte bien les maquettes spécifiées.
* On respecte l'arborescence des fichiers.
* On respecte l'API minimum pour le projet dans Android Studio (API 19). Ceci implique qu'on n'utilise pas des fonctions qui ne sont pas supportés par cette API.
* On tient compte des avertissements indiqués par les linters et on essaye de les résoudre.

## Clockify

* On enregistre tout le temps passé sur le projet sur clockify.
* On essaye de mettre et éteindre le timer pendant qu'on travaille plutôt que d'ajouter le temps manuellement par la suite.

## Trello

* On met le trello à jour une fois qu'on a terminé une User Story/Tâche Technique.
* Lorsqu'on ajoute une carte au trello, on s'assure que la carte à un titre, une description complète et les pièces jointes éventuels (maquette, shémas, liens vers une autre description).
* On essaye de mettre à jour (via les commentaires sur une carte par exemple) l'avancement de la user story / tâche technique.

## Utilisation du linter de PyCharm/Visual Studio Code et d'Android Studio
Un `linter` est une pratique qui vise à améliorer la qualité du code et celui-ci est directement implémenté dans notre IDE Android Studio et PyCharm. Il permet de détecter des erreurs de syntaxes et ainsi proposer à l'utilisateur de corriger celles-ci. 

## Pull request
Les `Pull Request` permettent d'informer les autres des modifications que nous avons apportées à une branche. Une fois qu'une pull request est ouverte, on peut discuter et examiner les modifications potentielles avec les développeurs/collaborateurs et ajouter des commits de suivi avant que les modifications ne soient fusionnées dans la branche de base.
Ceci permet donc d'avoir un oeil sur les modifications faites par chacun avant que celles-ci soient merge sur la branche develop. Pour conclure, la pull request évite de merge des bugs ou des erreurs de code.
