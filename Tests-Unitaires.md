# Tests Unitaires

## Front end

### Description du framework   

Nous allons utiliser le Framework JUnit5.
JUnit est un Framework mature pour permettre l'écriture et l'exécution de tests automatisés.

Les classes de tests JUnit 5 sont faciles à utiliser : basiquement, il suffit d'écrire une classe contenant des méthodes annotées avec @Test. Cependant, JUnit 5 est une réécriture complète de l'API contenue dans des packages différents de ceux de JUnit 4.

JUnit 5 permet certaines fonctionnalités :

* les tests imbriqués
* les tests dynamiques
* les tests paramétrés qui offrent différentes sources de données
* un nouveau modèle d'extension
* l'injection d'instances en paramètres des méthodes de tests


Sont architecture sépare :

* l'API
* le moteur d'exécution
* l'exécution et intégration

Attention JUnit 5 ne peut être utilisée qu'avec une version supérieure ou égale à 8 de Java : il n'est pas possible d'utiliser une version antérieure.

### Architecture 

La version 5 de JUnit est composée de trois sous-projets :

* JUnit Platform : propose une API permettant aux outils de découvrir et exécuter des tests. Il définit une interface entre JUnit et les clients qui souhaitent exécuter les tests (IDE ou outils de build par exemple)          
* JUnit Jupiter : propose une API reposant sur des annotations pour écrire des tests unitaires JUnit 5 et un TestEngine pour les exécuter       
* JUnit Vintage : propose un TestEngine pour exécuter des tests JUnit 3 et 4 et ainsi assurer une compatibilité ascendante          

L'objectif de cette architecture est de séparer les responsabilités des tests, d'exécution et d'extensions. Elle doit aussi permettre de faciliter l'intégration d'autres Frameworks de tests dans JUnit.

### Ecriture de tests

L'écriture de classes de tests avec JUnit 5 est similaire à celle avec JUnit 4 : il faut définir des méthodes annotées avec des annotations de JUnit5. Certaines de ces annotations ont été renommées, notamment celles relatives au cycle de vie des instances de tests et d'autres ont été ajoutées. Parmi celles-ci, JUnit 5 propose une annotation permet de définir un nom d'affichage pour un cas de test, une autre permet de définir un test imbriqué sous la classe d'une classe interne.


### Les annotations de JUnit5

| Annotation         | Rôle |
|--------------------|------|
| @Test              |  La méthode annotée est un cas de test. Contrairement à l'annotation @Test de JUnit, celle-ci ne possède aucun attribut   |
| @ParameterizedTest |  La méthode annotée est un cas de test paramétré    |
| @RepeatedTest      |  La méthode annotée est un cas de test répété  |
| @TestFactory       |  La méthode annotée est une fabrique pour des tests dynamiques  |
| @TestInstance      |  Configurer le cycle de vie des instances de tests    |
| @TestTemplate      |   La méthode est un modèle pour des cas de tests à exécution multiple   |
| @DisplayName       |  Définir un libellé pour la classe ou la méthode de test annotée    |
| @BeforeEach        |  La méthode annotée sera invoquée avant l'exécution de chaque méthode de la classe annotée avec @Test, @RepeatedTest, @ParameterizedTest ou @Testfactory. Cette annotation est équivalente à @Before de JUnit 4   |
| @AfterEach         |  La méthode annotée sera invoquée après l'exécution de chaque méthode de la classe annotée avec @Test, @RepeatedTest, @ParameterizedTest ou @Testfactory. Cette annotation est équivalente à @After de JUnit 4    |
| @BeforeAll         |  La méthode annotée sera invoquée avant l'exécution de la première méthode de la classe annotée avec @Test, @RepeatedTest, @ParameterizedTest ou @Testfactory. Cette annotation est équivalente à @BeforeClass de JUnit 4. La méthode annotée doit être static sauf si le cycle de vie de l'instance est per-class    |
| @AfterAll          |  La méthode annotée sera invoquée après l'exécution de toutes les méthodes de la classe annotées avec @Test, @RepeatedTest, @ParameterizedTest et @Testfactory. Cette annotation est équivalente à @AfterClass de JUnit 4. La méthode annotée doit être static sauf si le cycle de vie de l'instance est per-class.    |
| @Nested            |   Indiquer que la classe annotée correspond à un test imbriqué   |
| @Tag               |   Définir une balise sur une classe ou une méthode qui permettra de filtrer les tests exécutés. Cette annotation est équivalente aux Categories de JUnit 4 ou aux groups de TestNG   |
| @Disabled          |  Désactiver les tests de la classe ou la méthode annotée.  Cette annotation est similaire à @Ignore de JUnit 4    |
| @ExtendWith        |  Enregistrer une extension    |

Basiquement, il faut écrire une classe contenant des méthodes annotées pour implémenter les cas de tests ou le cycle de vie des tests. Les méthodes qui implémentent des cas de tests utilisent des assertions pour faire les vérifications requises.

### Les assertions

Les assertions ont pour rôle de faire des vérifications pour le test en cours. Si ces vérifications échouent, alors l'assertion lève une exception qui fait échouer le test.

Les assertions classiques permettent de faire des vérifications sur une instance ou une valeur ou effectuer des comparaisons. Ces assertions permettent de comparer les données obtenues avec celles attendues dans un cas de test.

| Egalite           | Nullite         | Exceptions     |
|-------------------|-----------------|----------------|
| assertEquals()    | assertNull()    | assertThrows() |
| assertNotEquals() | assertNotNull() |                |
| assertTrue()      |                 |                |
| assertFalse()     |                 |                |
| assertSame()      |                 |                |
| assertNotSame()   |                 |                |

***

## Back End

### Description du Framework de tests unitaires - unittest

Le cadre applicatif de tests unitaires unittest était au départ inspiré par JUnit et ressemble aux principaux frameworks de tests unitaires des autres langages. Il gère l'automatisation des tests, le partage de code pour la mise en place et la finalisation des tests, l'agrégation de tests en collections, et l'indépendance des tests par rapport au framework utilisé.

**Catégorie** : 

On distingue différentes catégories de tests :

* Tests unitaires : testent une partie (une unité) d’un système afin de s’assurer qu’il fonctionne correctement (build the system right)

* Tests d’acceptation : testent le système afin de s’assurer qu’il est conforme aux besoins (build the right system)

* Tests d’intégration : testent le système sur une plate-forme proche de la plate-forme cible

* Tests de sécurité : testent que l’application ne contient pas de failles de sécurité connues (injection de code, attaque XSS, …)

*Tests de robustesse : testent le comportement de l’application au limite des ressources disponibles (mémoire, CPU, …) sur la plate-forme


> Un test automatisé est un programme qui se découpe en trois étapes dites AAA pour Arrange, Act, Assert.

> Arrange

>     La mise en place de l’environnement : création et initialisation des objets nécessaires à l’exécution du test.
> Act

>     Le test proprement dit.
> Assert

>     La vérification des résultats obtenus par le test.


### Structure d’une classe de test


Les tests sont regroupés dans des classes de test. Généralement, on groupe dans une classe les tests ayant la même classe ou le même module comme point d’entrée. La classe de test doit impérativement héritée de unittest.TestCase. Les tests sont représentés par des méthodes dont le nom commence par test.

Par exemple , pour une famille d' API nous mettrons en place une clasee de tests Unitest.

**Exemple basique**

Le module unittest fournit un riche ensemble d'outils pour construire et lancer des tests. Cette section montre qu'une petite partie des outils suffit pour satisfaire les besoins de la plupart des utilisateurs.

Voici un test d'api : [ici](https://github.com/miguel-antoons/projet-integration/blob/develop/flask/tests.py)

Pour exécuter une classe de test, il faut utiliser la fonction unittest.main(). Pour permettre de rendre le module de test exécutable, on ajoute donc dans le fichier :

if __name__ == '__main__':
    unittest_main()

Il est possible d’exécuter des instructions avant et après chaque test pour allouer et désallouer des ressources nécessaires à l’exécution des tests. On redéfinit pour cela les méthodes setUp() et tearDown().

Pour réaliser les assertions, une classe de test hérite de unittest.TestCase des méthodes d’assertion.

| Méthode      |       vérifie      |   
|---------------------------|----------------------|
| assertEqual(a, b)         | a == b               |   |
| assertNotEqual(a, b)      | a != b               |  
| assertTrue(x)             | bool(x) is True      |   
| assertFalse(x)            | bool(x) is False     |   
| assertIs(a, b)            | a is b               |   
| assertIsNot(a, b)         | a is not b           |   
| assertIsNone(x)           | x is None            |  
| assertIsNotNone(x)        | x is not None        |   
| assertIn(a, b)            | a in b               |  
| assertNotIn(a, b)         | a not in b           |   
| assertIsInstance(a, b)    | isinstance(a, b)     |  
| assertNotIsInstance(a, b) | not isinstance(a, b) |  

Toutes ces méthodes acceptent le paramètre optionnel msg pour passer un message d’erreur à afficher si l’assertion échoue.

### Exécution des tests

commande de tests : python3 -m unittest fichier_test.py






