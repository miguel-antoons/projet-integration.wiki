## Aspects du projet à  mettre en valeur


### Utilisation d'un Raspberry

Durant notre projet nous avons décidé d'utiliser une raspberry qui permet de travailler en coalition avec notre application. Une application connectée et à un raspberry pour automatiser certaines tâches.

### Création d'une application mobile avec le langage Kotlin:

**Kotlin** est un langage de programmation orienté objet, qui a été développé et mis au point par l’entreprise _JetBrains_ (éditeur de l'IDE IntelliJ) en 2016. Kotlin s’inspire fortement de **Java** : ces deux langages de programmation ne sont certes pas compatibles, mais Kotlin peut être transformé en bytecode lisible par une machine virtuelle Java (JVM), il est donc 100 % interopérable. Il est fortement utilisé pour du développement mobile, c'est l'usage que nous en avons fait dans le cadre de ce projet.

> Pourquoi mettre en avant ce langage de programmation ? 

Kotlin fût un nouveau langage à apprendre pour chacun des membres du groupe. C'est une toute autre logique de programmation que les langages que nous avons eu la chance d'apprendre en première et deuxième baccalauréat (HTML, CSS, JavaScript, Python, C, ...).  
Le frontend fonctionne principalement avec des fichiers **.xml** qui sont eux mêmes instanciés via des fragments, class, views, ... Plus d'informations concernant les spécificités de Kotlin via ce [lien](https://medium.com/@jrm.guimberteau/pr%C3%A9sentation-de-kotlin-78bbdb712e15).  
Pour conclure, nous avons dû consacrer beaucoup de temps à l'apprentissage de ce nouveau langage afin d'avancer dans le projet et enfin arriver à un résultat concluant. 

### Le respect du framework SCRUM
<img src="https://github.com/miguel-antoons/projet-integration/blob/master/SCRUM_smartfrige.png" width="900">  

Nous tenons à mettre en avant la **rigueur** apportée au framework SCRUM lors de ce projet. Comme montré ci-dessus, nous avons respecté les différentes étapes de SCRUM : sprint backlog, sprint planning, daily scrum, sprint retrospective, sprint review, ... Nous avons respecté à la lettre ces différents événements et nous avons pris des notes lorsque cela était nécessaire.

### Connexion de bout en bout (application, base de données, Raspberry)

Toutes les connexions ont été pensées et mise en place par les membres de l'équipe SmartFridge , mettre nos savoirs en commun de 3 années à l'Ephec et en externe pour mettre en place l'architecture SmartFridge.

Nous avons fonctionné par itération pour l'ensemble des éléments qui constituent nos connexions de l'application au Raspberry. 

### Schéma de l'architecture réseau

![Schéma réseau](https://media.discordapp.net/attachments/692057429143453706/919216975048245288/Schema_dutilisation_de_SmartFridge.png?width=1101&height=676)

Voici le schéma architectural de notre projet intégration : 

* **Le port HTTP effectue une redirection automatique vers le port HTTPS**

### Schéma fonctionnement de l'application

![schéma fonctionnement](https://camo.githubusercontent.com/ffaabb968fefac6df28778daf1d676d537e4715e56b55ab65a7c5c13eb2f686a/68747470733a2f2f6d656469612e646973636f72646170702e6e65742f6174746163686d656e74732f3838383337303030333530343638393135322f3838393532393635393932353039303332342f53637265656e73686f745f323032312d30392d32305f61745f31372e31302e34392e706e673f77696474683d353939266865696768743d363736)

### Pull request


