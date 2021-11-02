# GitFlow

Dans le cadre d'une intégration continue, nous avons décidé d'utiliser le workflow "GitFlow" afin de clarifier nos différentes versions du projet.

Ce workflow utilise deux branches au lieu d'une seule branche principale,  _main_ pour sauvegarder l'historique du projet et _develop_ afin d'intégrer les différentes fonctionnalités. 

## Initialisation du workflow:

Nous devons d'abord créer la branche _develop_ et _review_ à l'aide des commandes suivantes :
`git branch develop`
`git push -u origin develop`

## Travailler avec GitFlow

Une fois cela fait, nous allons créer une branche par fonctionnalité, de cette manière, le projet sera clairement et proprement découpé. Ces branches de fonctionnalités seront ensuite pushées vers la branche develop.

Pour créer une branche de feature il suffit de taper les commandes suivantes :
`git checkout develop`
`git checkout -b feature_branch`

Une fois la feature terminée, il suffit de faire une _pull request_ avec les commandes suivantes :
`git checkout develop` suivi de `git add -A` afin d'ajouter nos nouveaux fichiers et modifications ( `peut être vérifié avec git status` ). On tape ensuite `git commit` afin que le terminal nous ouvre un editeur de texte pour remplir notre message de commit.
Le format suivant est à respecter:

* **TAG: TITLE**
* **BLANK LINE**
* **WHY**

Le _TAG_ correspond à la modification ( ADD, REMOVE, EDIT), ensuite on tape un titre puis une laisse une ligne blanche.
Le _WHY_ correspond à pourquoi faisons nous ce changement ( un lien vers la US est utile ). Une fois cela fait il suffit de faire _esc_ puis _:x_ ce qui conclu notre commit. 
 
Ensuite, afin d'éviter les conflits lors du merge de la pull request, il faut mettre à jour la branche develop et rebase la feature_branch par dessus ces mises à jours. Pour ce faire, il suffit d'entrer les commandes suivantes : 
`git checkout develop`
`git pull`
`git checkout feature_branch`
`git rebase develop`

Il se peut que le rebase se fasse sans problème. Dans le cas contraire, la commande demande de résoudre les conflits avant de continuer. Il faut donc retrouver ces conflits (les fichiers ayant des conflits sont cités lors de l'output de la commande `git rebase develop`) et les résoudre. Une fois les conflits résolus, exécutez la commande suivante : 
`git add <fichier avec conflits résolus>`
`git rebase --continue`  

Ceci devrait cloturer le rebase et résoudre les éventuels conflits avec la branche develop.

Une fois cela fait, il nous reste à taper la commande `git push origin feature_branch`. un lien vers github va apparaitre, il suffit de cliquer dessus.

Il s'agit en fait de la pull request, nous devons donc la completer puis notifier nos collaborateurs afin qu'ils valident le commit.

**ATTENTION** dans la pull request en haut à gauche, sélectionner la base _develop_ et pas _master_.

Les branches _Hotfix_ permettent de gérer facilement les bugs découvert. Pour utiliser les branches _Hotfix_, il suffit de taper :
`git checkout develop`
`git checkout -b hotfix_branch`

Une fois la hotfix terminée :
`git checkout develop`
`git merge hotfix_branch`
`git branch -D hotfix_branch`

Le soir avant la fin d'un sprint, nous allons merge notre branche _develop_ sur notre branche _master_ ce qui permettra de facilement suivre l'évolution du projet à travers les différents sprints.

### Se mettre à jour

Pour cela, il nous suffit de taper `git checkout develop` suivi de `git pull origin develop --ff-only`.

## Schéma GitFlow

![Schéma GitFlow](https://wac-cdn.atlassian.com/dam/jcr:61ccc620-5249-4338-be66-94d563f2843c/05%20(2).svg?cdnVersion=1507)

Source de GitFlow: https://www.atlassian.com/fr/git/tutorials/comparing-workflows/gitflow-workflow
