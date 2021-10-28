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


## Back End