# GitFlow

Dans le cadre d'une intégration continue, nous avons décidé d'utiliser le workflow "GitFlow" afin de clarifier nos différentes versions du projet.

Ce workflow utilise deux branches au lieu d'une seule branche principale,  _main_ pour sauvegarder l'historique du projet et _develop_ afin d'intégrer les différentes fonctionnalités. 

## Initialisation du workflow:

Nous devons d'abord créer la branche _develop_ à l'aide des commandes suivantes :
`git branch develop`
`git push -u origin develop`

## Travailler avec GitFlow

Une fois cela fait, nous allons créer une branche par fonctionnalité, de cette manière, le projet sera clairement et proprement découpé. Ces branches de fonctionnalités seront ensuite pushées vers la branche develop.

Pour créer une branche de feature il suffit de taper les commandes suivantes :
`git checkout develop`
`git checkout -b feature_branch`

Une fois la feature terminée, il suffit de la merge avec les commandes suivantes :
`git checkout develop`
`git merge feature_branch`

En temps normal, nous devrons également travailler avec une branche release, mais nous n'allons pas le faire, car notre projet n'est pas assez conséquent pour qu'une telle utilisation ait du sens. Nous allons donc nous limiter aux branches _Hotfix_ qui permettent une correction de bugs rapide.

Pour utiliser les branches _Hotfix_, il suffit de taper :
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
