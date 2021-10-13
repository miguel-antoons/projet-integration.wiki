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

**TAG: TITLE**
**BLANK LINE**
**WHY**

Le _TAG_ correspond à la modification ( ADD, REMOVE, EDIT), ensuite on tape un titre puis une laisse une ligne blanche.
Le _WHY_ correspond à pourquoi faisons nous ce changement ( un lien vers la US est utile ).

Une fois cela fait il suffit de faire _esc_ puis _:x_ ce qui conclu notre commit. Une fois cela fait, un lien vers github va apparaitre, il suffit de cliquer dessus.

Il s'agit en fait de la pull request, nous devons donc la completer puis notifier nos collaborateurs afin qu'ils valident le commit.

Les branches _Hotfix_ permettent de gérer facilement les bugs découvert. Pour utiliser les branches _Hotfix_, il suffit de taper :
`git checkout main`
`git checkout -b hotfix_branch`

Une fois la hotfix terminée :
`git checkout main`
`git merge hotfix_branch`
`git checkout develop`
`git merge hotfix_branch`
`git branch -D hotfix_branch`

## Schéma GitFlow

![Schéma GitFlow](https://wac-cdn.atlassian.com/dam/jcr:61ccc620-5249-4338-be66-94d563f2843c/05%20(2).svg?cdnVersion=1507)

Source de GitFlow: https://www.atlassian.com/fr/git/tutorials/comparing-workflows/gitflow-workflow
