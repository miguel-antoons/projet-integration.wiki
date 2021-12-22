# Tests d'Intégration

Pour les tests d'intégration du côté du front-end (écrits en kotlin)on utilise les même librairies qu'utilisés pour les tests unitaires. La différence avec les tests unitaires est l'utilisation des mock pour simuler un serveur web et simuler certains composants du programme. Les librairies utilisés sont donc : 
* Pour la simulation de composants (classes, methodes) kotlin : **Mockito**, un librairie qui prend forme du composant qu'on souhaite simuler et qui permet au développeur de prédéfinir les réponses de chaque méthode et/ou fonctions appartenants au composant simulé.
* Pour la simulation d'un serveur web (pour les tests d'api) : **MockWebServer**, cette librairie permet de prédéfinir des réponses à envoyer au programme et également de récupérer les données envoyés par le programme kotlin. Par la suite, on compare les éléments envoyés à ce qu'on attendait avoir.

## Sources

* <https://medium.com/@denais.jeremy/testing-your-api-calls-on-android-3e21af803a92>
* <https://github.com/mockito/mockito-kotlin>
* <https://github.com/square/okhttp/tree/master/mockwebserver>
* <https://www.baeldung.com/kotlin/mockito>
 
