## Aspects du projet à  mettre en valeur


### Création d'une application mobile avec le langage Kotlin:

**Kotlin** est un langage de programmation orienté objet, qui a été développé et mis au point par l’entreprise _JetBrains_ (éditeur de l'IDE IntelliJ) en 2016. Kotlin s’inspire fortement de **Java** : ces deux langages de programmation ne sont certes pas compatibles, mais Kotlin peut être transformé en bytecode lisible par une machine virtuelle Java (JVM), il est donc 100 % interopérable. Il est fortement utilisé pour du développement mobile, c'est l'usage que nous en avons fait dans le cadre de ce projet.

> Pourquoi mettre en avant ce langage de programmation ? 

Kotlin fût un nouveau langage à apprendre pour chacun des membres du groupe. C'est une toute autre logique de programmation que les langages que nous avons eu la chance d'apprendre en première et deuxième baccalauréat (HTML, CSS, JavaScript, Python, C, ...).  
Le frontend fonctionne principalement avec des fichiers **.xml** qui sont eux mêmes instanciés via des fragments, class, views, ... Plus d'informations concernant les spécificités de Kotlin via ce [lien](https://medium.com/@jrm.guimberteau/pr%C3%A9sentation-de-kotlin-78bbdb712e15).  
Pour conclure, nous avons dû consacrer beaucoup de temps à l'apprentissage de ce nouveau langage afin d'avancer dans le projet et enfin arriver à un résultat concluant. 

### Le respect du framework SCRUM
<img src="https://github.com/miguel-antoons/projet-integration/blob/master/SCRUM_smartfrige.png" width="900">  

Nous tenons à mettre en avant la **rigueur** apportée au framework SCRUM lors de ce projet. Comme montré ci-dessus, nous avons respecté les différentes étapes de SCRUM : sprint backlog, sprint planning, daily scrum, sprint retrospective, sprint review, ... Nous avons respecté à la lettre ces différents événements et nous avons pris des notes lorsque cela était nécessaire.

### Pull request

Les `Pull Request` permettent d'informer les autres des modifications que nous avons apportées à une branche. Une fois qu'une pull request est ouverte, on peut discuter et examiner les modifications potentielles avec les développeurs/collaborateurs et ajouter des commits de suivi avant que les modifications ne soient fusionnées dans la branche de base. Ceci permet donc d'avoir un oeil sur les modifications faites par chacun avant que celles-ci soient merge sur la branche develop.

> **En pratique :**  

Il ne s'agissait plus uniquement de faire un `git add .` , `git commit -m " "` et `git push` comme en BAC 2. Toute une procédure était de mise afin que la pull request puisse être créée et reviewée par les autres membres du groupe. Le reviewer a accès à tous les fichiers et toutes les modifications qui ont été effectuées, ainsi il vérifie si aucune erreur a été commise. Si des erreurs sont détectées, le reviewer refuse le merge de la branche sur develop.

> **La procédure à suivre afin de créer la pull review :**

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



