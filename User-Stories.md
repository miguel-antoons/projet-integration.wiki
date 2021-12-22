## User Stories

### US 01 : Menu d'Accueil

🕤 **Story Points :**

- **Sprint 1 :** 4.3
- **Sprint 2 :** 2.0

---

📌 **Préconditions :**

* **Technique :**
     + Le "squelette" de l'app mobile doit être prêt.
* **US :**
/

---

🔎 **Détails :**

En tant qu'utilisateur, je veux pouvoir comprendre le but de l'application en me retrouvant sur un menu d'accueil lorsque je l'ouvre. Je veux aussi avoir un résumé de l'état de mes scanner.

---

✅ **Critères de validation :**

* Un bouton permet de comprendre comment jumeler un scanner à l'app
* Un espace est prévu pour les stats concernant l'humidité et la température des scanners.
* Une topbar pour l'activity

---

✏️ **Maquette :**

![accueil](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/07.png)

### US 02: Ajouter et supprimer des aliments manuellement

🕤 **Story Points :**

- **Sprint 1 :** 4.2
- **Sprint  2 :** 5
- **Sprint 3 :** 3

---

📌 **Préconditions :**

* **Technique :**
     + Le "squelette" de l'app mobile doit être prêt.
* **US :**
/

---

🔎 **Détails :**

En tant qu'utilisateur, je veux pouvoir ajouter manuellement un aliment à la liste de mon application (en entrant le code barre). Je veux également avoir la possibilité de le supprimer.

Lors de l'ajout du produit, plusieurs informations sur celui-ci seront également rajouté à la base de données. Si le produit ne possède pas de code barre, le client pourra rajouter manuellement les différentes informations  du produit (nom, quantité, ingrédients, ...)

**Information du produit :**
- La quantité
- La date de péremption (si le client l'a indiqué dans l'application)
- les ingrédients (récupéré grâce au code barre et une api)
- les valeurs nutritionnelles (récupéré grâce au code barre et une api)
    -Énergie
    -Matières grasses
    -Glucides
    -Protéines
    -Sel

---

✅ **Critères de validation :****

* Je peux cliquer sur une icône + afin d'ajouter l'aliment désiré
* Je peux entrer le code barre, nom, la quantité et la date de péremption de cet aliment
* Je peux visionner la liste de tous mes aliments
* Je peux cliquer sur - afin de supprimer un élément ou diminuer la quantité de l'aliment
* Je peux modifier les données d'un aliment en cliquant sur celui-ci

---

📋 **Tâches par membre de l'US**

* **Ben-Tahri Merwane**

   * Liaison de la page liste de produit vers ajout de produit avec un bouton.
   * Formulaire d'ajout de produit et la vérification des champs plus récupérations des valeurs.

* **ANTOONS Miguel**

   * Liste permettant la visualisation aliments.
   * La récupération des informations du formulaire pour les afficher.

---

✏️ **Maquette :**


![ajout](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/09.png)

### US 03: Menu de Navigation

🕤 **Story Points :**

- **Sprint 1 :**  3.7.
- **Sprint 2 :** 2.

---

📌 **Préconditions :**

* **Technique :**
     + Le "squelette" de l'app mobile doit être prêt.

* **US :**
/

---

🔎 **Détails :**

En tant qu'utilisateur, je veux pouvoir naviguer d'une page à une autre avec un menu de navigation.

---

✅ **Critères de validation :**

* Ma barre de navigation est conforme à la maquette.
* Je peux naviguer entre les différentes pages.

---

✏️ **Maquette :**


![accueil](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/07.png)

### US 04: Sauvegarde de mes listes

🕤 **Story Points :**

- **Sprint 1 :** 4.8
- **Sprint 2 :** 5.0
- **Sprint 3 :** 5.0

---

📌 **Préconditions :**

* **Technique :**
     + TT 05 et TT 07
* **US :**
     + US 01
     + US 02

---

🔎 **Détails :**

En tant qu'utilisateur, je veux pouvoir visualiser la liste des aliments que j'ai rajouté et je veux qu'elle soit sauvegardée en temps réel même si je me déconnecte et reconnecte plus tard.

---

✅ **Critères de validation :**

* Je peux quitter ma session et revenir dessus et constater que ma liste n'a pas bougée.
* Quand j'ajoute un aliment ou que je le supprime je reçois un message qui valide mon action.

---

✏️ **Maquette :**

![ajout](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/09.png)

### US 5.1 : Inscription du compte

🕤 **Story Points :**

**Sprint 3 :** 13

---

📌 **Préconditions :**

* **Technique :**
     + TT 05
     + TT 03
     + TT 07

* **US :**
/

---

🔎 **Détails :**

En tant que nouveau utilisateur, je veux pouvoir créer un compte sur l'application lors du lancement de cette dernière afin de pouvoir plus tard me connecter et sauvegarder mes données.

Lors du lancement de l'application l'utilisateur se voit offrir la possibilité de créer un compte via un formulaire ( username, adresse mail et password. Un second input confirmation du password doit être ajouté afin de s'assurer de ne pas avoir fait de fautes.
Attention : 
- Le username doit être unique c'est pourquoi l'utilisation de l'API GET est de recourt pour cette US. 
- Le password doit contenir au moins 6 caractères dont une majuscule et chiffre.

Pour conclure, lorsque l'utilisateur a rempli tous les champs, une API POST est donc crée afin d'insérer les données propres à celui-ci dans la base de données.

---

✅ **Critères de validation :**


* Quand je lance l'application on me propose de m'inscrire via un bouton _"S'inscrire"_.
* Je peux entrer mon username unique, mon adresse mail unique et un mot de passe conforme à la sécurité minimale.
* Je dois confirmer mon password (identique donc au champ password).
* Je suis ramené à la page connexion lorsque l'API POST renvoie une réponse 200.

---

✏️ ** Maquette :**

![ajout](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/03.png)

### US 5.2 : Ajout QR code client

🕤 **Story Points :**

**Sprint 3 :** 8

---

📌 **Préconditions :**

* **Technique :**
     + TT 05
     + TT 03
     + TT 07
* **US :**
     + US 5.1 : Inscription du compte

---

🔎 **Détails :**

En tant que nouveau utilisateur, je veux pouvoir visualiser mon QR code généré lors de l'inscription sur la page **settings** afin de jumeler mon compte avec un Raspberry.

Lors du lancement de l'application l'utilisateur se voit offrir la possibilité de créer un compte via un formulaire ( username, adresse mail et password). Lorsque celui-ci est créé, un QR code est généré en fonction de son username (petit rappel : celui-ci est unique).

Etant donné que le username est unique, deux utilisateurs n'auront pas deux QR code identiques.
Nous pouvons retrouver le QR code sur la page **settings** de l'application.
Ce QR code permet de jumeler le compte utilisateur à son Raspberry afin que le scan automatique des aliments soit directement inscrit dans son compte.

---

✅ **Critères de validation :**

* Quand je me connecte à mon compte, et que je me dirige sur la page settings, je constate un QR code qui m'est associé.

---

✏️ **Maquette :**

![ajout](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/14.png)

### US 06 : Connexion à mon compte

🕤 **Story Points :**

- **Sprint 3 :** 8

---

📌 **Préconditions :**

* **Technique :**
     + TT 05
     + TT 03
     + TT 07
* **US :**
     /

---

🔎 **Détails :**


En tant que nouveau utilisateur, je veux pouvoir me connecter à mon compte en rentrant mes identifiant pour voir mes listes.

Lors du lancement de l'application l'utilisateur se voit offir la possibilité de créer un compte OU de pouvoir se logger si il en possède déjà un.
Il doit alors simplement taper son adresse mail ou username ainsi que son password pour pouvoir rentrer dans l'application. Une fois loggé, les données de l'utilisateur doivent s'afficher.

---

✅ **Critères de validation :**

* Quand je lance l'application on me propose de m'inscrire ou me logger.
* Je dois entrer mon mail ou username ainsi que mon password pour me logger.
* Je récupère bien mes données et listes une fois loggé.

---

✏️ **Maquette :**

![ajout](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/02.png)

### US 07 : Reset Password

🕤 **Story Points :**

- Sprint 3 : 8

---

📌 **Préconditions :**

* **Technique :**
     + TT 05
     + TT 03
     + TT 07

* **US :**
     /

---

🔎 **Détails :**


En tant que nouveau utilisateur, je veux pouvoir reset mon mot de passe si jamais j'ai oublié l'ancien.

Lorsque l'app se lance l'utilisateur peut se connecter mais si il oublie son password, il peut cliquer sur un lien en dessous des formulaires pour recevoir un email. L'email envoyé sera un nouveau password généré aléatoirement et respectant les normes de sécurité. L'utilisateur pourra le changer ultérieurement dans les settings ( autre US ).

---

✅ **Critères de validation :**


* Quand je me connecte, je peux facilement réinitialiser mon mot de passe si je l'ai oublié en cliquant sur un lien
* Je reçois un email avec un nouveau mot de passe généré aléatoirement
* Je peux me connecter avec ce nouveau mot de passe

---

📋 **Tâches par membre de l'US**


+ Ben-Tahri Merwane

   * Page pour l'envoie de mail.
   * Backend Pour l'envoie de Mail
   * Page pour la vérification de mot de passe
   * Backend pour la vérification de code
   * Mise en place de la page Mises à jour du mot de passe
   * Backend modification de code

+ Alexis Lapraille

   * Mise  en forme de la page Mises à jour du mot de passe

---

✏️**Maquettes :**

![ajout](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/04.png)

![ajout](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/05.png)
![reset](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/06.png)

### US 08: Jumelage entre le Raspberry et l'application

🕤 **Story Points :**

- Sprint 3 : 13
- sprint 4 : 8

---

📌 **Préconditions :**

* **Technique :**
     + TT 05
     + TT 03
     + TT 07
     + TT 10
     + TT 11
* **US :**
     + US 05 : Inscription

---

🔎 **Détails :**

En tant que nouveau utilisateur, je veux pouvoir relier mon application au raspberry.

Le QR code généré lors de l'inscription permet de jumeler le téléphone au raspberry. Lorsque l'utilisateur scan son QrCode avec le raspberry, celui-ci va rechercher dans la db à quel utilisateur correspond le QR code. Une fois trouvé, le raspberry envoie une notif au téléphone pour confirmer le jumelage et les prochaines données seront envoyées sur le compte correspondant au QR code.

---

✅ **Critères de validation :**

* Je peux scanner mon QR code.
* Le raspberry trouve mon QR code et le reconnait.
* Mon raspberry échange des données uniquement sur mon compte.
* Je reçois une notification pour confirmer le jumelage.

---

✏️ **Maquette :**

![ajout](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/14.png)

### US 09: Scan automatique des aliments

🕤 **Story Points :**

- **Sprint 1 :** 16.5
- **Sprint 4 :** 2

---

📌 **Préconditions :**

* **Technique :**
     + La squelette de l'application est créée et fonctionnelle,
     + Le lecteur de code-barre est prêt pour l'installation,
     + Un serveur web de développement doit être disponible,
     + Une version de développement de la base de données est disponible,
     + Le Raspberry est installé et fonctionnel.

* **US :**
/

---

🔎 **Détails :**

En tant qu'utilisateur, je veux pouvoir scanner le code barre d'un aliment et que celui-ci s'ajoute automatiquement à ma liste avec les bonnes informations.

---

📋 **Description Technique : **

Pour ce faire, il faut qu'un lecteur de code barre est connecté au Raspberry. L'utilisateur doit alors pouvoir scanner un code barre en le plaçant devant le lecteur, sans devoir appuyer sur un bouton. Depuis là, le Raspberry envoi les données de ce code barre au serveur web à l'aide d'une API. Cet API doit envoyer le code barre et la quantité au serveur web.
Le serveur web va ensuite rechercher (en utilisant l'API https://world.openfoodfacts.org/api/v0/product/.json) le nom, les ingrédients et la valeur nutritionelle du produit à l'aide du code barre et ajoute ces informations à la base de données. Ces produits doivent bien sûre être liés à l'utilisateur en question. Certaines informations doivent être modifiables par l'utilisateur. Les informations modifiables sont :

* Nom

* Quantité

* Date de Péremption

* La catégorie

* L'emplacement du produit

Enfin, l'utilisateur doit pouvoir entrer la date de péremption du produit scanné à l'aide de l'application.

---

✅ **Critères de validation :**

* Je peux scanner un produit à l'aide du Raspberry et celui-ci apparaît dans ma liste, sur l'application,
* Lorsqu'un produit a été scanné par le Raspberry le nom, les ingrédients et la valeur nutritionnelle est ajouté à la liste des produits dans l'application,
* Lorsqu'un produit est ajouté à la liste de produits dans l'application, les champs nom, quantité et date de péremption restent modifiables,
* Lorsque un produit n'est pas ajouté dans la liste, l'application notifie l'utilisateur de cet événement,

### US 10: RGPD

🕤 **Story Points :**

- **Sprint 4** : 3

---

📌 **Préconditions :**

* **Technique :**
     + Relatives aux TT de l'US 5.1 : Inscription.

* **US :**
     + US 5.1 : Inscription.

---

🔎 **Détails :**

- En tant qu'utilisateur je veux pouvoir être informé du RGPD de l'application avant même de devoir entrer mes informations personnelles.
- Insérer dans la page inscription une case à cocher avec un lien/pop-up des règles RGPD.

---

✅ **Critères de validation :**

* La section du wiki est complète.
* Lorsque je crée un compte, je dois cocher la case j'accepte les RGPD.
* Quand je clique sur le lien du rgpd de l'application, un pop up s'ouvre avec toutes les informations relatives au RGPD.
* Je ne peux pas créer de compte sans avoir accepté les RGPD.

---

📋 **Répartition des tâches :**

- **Eliott Lepage :**
   - Tout l'aspect développement.

- **Alexis Lapraille :**
   - Il a complété la majorité de la section GDPR sauf "termes d'utilisation".

---

✏️ **Maquette :**

![accueil](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/03.png)

### US 11 : Notifications

🕤 **Story Points :**

- **Sprint 1 :** 3.5
- **Sprint 5 :** 5

---

📌 **Préconditions :**

* **Technique :**
     + Le frontend de l'application doit être créé (TT 03)

* **US :**
     + US 01 : Menu d'accueil
     + US 02: Ajout d'aliments

---

🔎 **Détails :**

En tant qu'utilisateur, je veux pouvoir recevoir des notifications lorsqu'un cela fait trop longtemps que je n'ai pas ouvert l'application.

Lorsqu'un produit est ajouté (que ce soit manuellement ou automatiquement), sa date de péremption est enregistrée. Je veux pouvoir recevoir une notification sur l'écran de verrouillage de mon téléphone (si jamais celui-ci est verrouillé) ou directement sur mon écran si je suis occupé dessus dans le cas où un de mes produits arriverait bientôt à sa date de péremption (3 jours par défaut). Dans ce cas-ci, je veux avoir un message indiquant "Le produit X approche de sa date de péremption, pensez à le manger !". Dans le cas où un produit périmerait le jour même, je veux recevoir une notification avec le message "Le produit X doit être mangé aujourd'hui !". Les notifications sont envoyées à 12:00.

Il faut également que l'utilisateur puisse désactiver les notifications pour les produits désirés. Dans l'application, dans les listes, les produits avec une date approchant les 3 jours doivent se retrouver avec un point d'exclamation rouge à côté de la ligne. Pour les produits périmés le jour même, il faut 3 points d'exclamation.

---

✅ **Critères de validation :**

* Je peux recevoir une notification sur mon téléphone (écran verrouillé et écran d'accueil) lorsque je ne me suis plus connecté sur l'application depuis plus de deux jours.
* Je ne reçois pas de notifications si j'ai ouvert l'application il y a moins de deux jours.
* Dans ma liste de produits, je peux voir les produits presque périmés (3 jours) à l'aide d'une bulle de couleur à droite de sa ligne. La boule a une couleur différente en fonction de l'état du produit.
* Je reçois la notification à 12:00.

---

✏️ **Maquette : **

![liste](https://trello.com/1/cards/614dc897ff7463339709a105/attachments/615e012ce9110c0c2407db51/download/liste_produits.png)
![legende](https://trello.com/1/cards/614dc897ff7463339709a105/attachments/615e014ccf2f260aa6805a09/download/legende_produits.png)

### US 12 : État du lieu de conservation des aliments


🕤 Story Points :
===============

    Sprint 1 : /
    Sprint 5 : 8

📌 Préconditions :
================

* La page Lieux de stockage doit être faite pour réceptionner les données de températures et humidités.
* L'application dois être connectée au VPS. 
* Le Raspberry est installé et fonctionnel.
* le capteur d'humidité et de température doit être connectée au Raspberry et faire son travail.
* les données doivent être envoyées du Raspberry vers le VPS.
* Une base de données doit être préparée pour réceptionner les données.
   
        
🔎 Détails :
=============


_**US** : En tant qu'utilisateur , j'aimerais pouvoir dans mon application avoir une zone me permettant la visualisation de la température et le taux d'humidité du lieu où sont conservé mes aliments._

---

### 📋 Utilisateurs :

L'utilisateur est considéré comme toute personne qui possède un capteur de température et humidité sur son rasberry.

---

### 📋 Description Technique

Pour ce faire , il faut que mon Raspberry soit dans le même lieu (frigo, armoire) que les aliments. Le rasberry devra être équipé d'un capteur pour l'humidité et la température , dans notre cas nous utiliserons le **[DHT22 temperature-humidity sensor + extras](https://www.adafruit.com/product/385)** celui-ci nous permet de jouer les deux fonctions. Une fois que le Raspberry pie effectue la capture d'humidité et de température , les informations seront envoyer du Raspberry vers une base de données.

Enfin l'utilisateur doit voir dans l'application une zone où il verra la température et l'hygrométrie 

---

✅ Critères de validation :
===============


* Le rasberry doit capter les données  automatiquement lorsqu'il y à un grand changement de températures ou d'humidité.
* Le rasberry doit envoyer les données avec l'ID du rasberrry pour les liées à  l'utilisateur.
* L'application SmartFridge doit pouvoir récupérer les données de températures et d'humidités pour l'utilisateur qui utilise le rasberry.
* Je peux voir les données de températures et d'humidités datées dans la page Lieu de conservation de l'application SmartFridge.


### ✅ Tâches Techniques

* Connecter le capteur d'humidité et température au Raspberry.
* Configurer le Raspberry pour utiliser le capteur.
* Connecter le Raspberry au VPS.

### Taches effectuer par membres

**Lapraille Alexis :**

* Un script qui récupère les données des capteurs.

**Danlee Maxime :**

* Liaison entre la page Smartfridge état des lieux et les données du rasberry sur le vps

**Ben-Tahri Merwane :**

* Envoie des données lors de changements de températures et humidités vers le VPS.

🪖 Maquette
==============

![Etat du Lieu de conservation d'aliments](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/07.png)

👩🏽 Vérificateur : 

Nom : Cécile Bonnet <br>
Groupe : Cajacci Caméra IA 

### US 13 : Page Connecter un SmartFridge

🕤 **Story Points :**

 - **Sprint 4 :** 3

---

📌 **Préconditions :**

* **Technique :**
     TT 06 : Préparation du Frontend.

* **US :**
     * US 01.

---

🔎 **Détails :**

En tant qu'utilisateur, je veux pouvoir savoir comment jumeler mon appareil à un SmartFridge car à une page dédiée.

---

✅ **Critères de validation :**

* Je peux me rendre sur une page dédiée à l'explication du jumelage entre mon mobile et la SmartFridge.

---

✏️ **Maquette :**

![ajout](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/08.png)

### US 14 : Trier la liste des aliments

:arrow_down_small: Kano : **Enthousiaste**

🕤 **Story Points :**

- Sprint 6 : **3**

---

📌 **Preconditions :**

**Technical:**

- Le squelette de l'application doit être créé.
- La base de données doit également être créée car on y trouve toutes les données correspondants aux aliments.
- La user story US01 : _ajouts et suppressions d'aliments_ doit être terminée.

---

📋 **Utilisateur :** 

L'utilisateur est toute personne qui souhaite accéder à sa liste d'aliments.

---

📋 **Detail :**

En tant qu'utilisateur, je veux pouvoir trier ma liste d'aliments par catégorie ( produits laitiers, viandes, fruits, légumes, ...), par ordre alphabétique ou par date de péremption.

Les aliments scannés ou manuellement introduits dans l'application se retrouveront sur une page à cet effet. Une large section / bouton sera situé en haut de la page juste au dessus de la liste des aliments. L'état par défaut du bouton sera 'default'. Lorsque l'utilisateur clique sur ce bouton, plusieurs catégories de filtre lui seront proposées. Voici les différentes catégories :

- Date de péremption ascendant et descendant
- Ordre alphabétique ascendant et descendant
- Fruits
- Légumes
- Viandes
- Produits laitiers
- Sauces
- Boissons
...

Lorsque le choix a été effectué par l'utilisateur, un tri sera effectué en fonction de ce même choix.

---

**Un deuxième filtre** sous forme de flèches est disponible :
- Il permet de filtrer par ordre ascendant ou descendant les différents aspects répertoriés dans un produit/aliment : ordre alphabétique, date de péremption, couleur de péremption et enfin lieu de stockage.

---

**Important** : Lorsque l'utilisateur introduit un produit manuellement, il devra encoder la catégorie associée au produit. (Chose importante mis en valeur mais la personne en charge du développement de l'US ne doit pas se charger de le faire !

---

🔍 **Critère de validation :**

- Je peux trier par catégorie via le menu déroulant au dessus de la page.
- Lorsque j'ajoute manuellement un produit on me demande d'entrer la catégorie du produit.
- Je peux trier mes produits par leur date de péremption ascendante et descendante.
- Je peux trier par ordre alphabétique ascendant ou descendant.
- je peux trier les produits en fonction de leur lieu de stockage (armoire, frigo).
- Je peux filtrer les produits en fonction de la boule de couleur correspondant au niveau de la date de péremption.

---

✅ **Vérification des données :**
- La sélection du filtre de catégorie est une liste préalablement déterminée, ce n'est pas à l'utilisateur de la choisir.
- L'utilisateur peut uniquement appliquer un filtre à la liste.

---

⚪️ **Exemple générique :**

En tant qu'utilisateur, je veux pouvoir trier ma liste d'aliments par catégorie ( produits laitiers, viandes, fruits, légumes, ...), par ordre alphabétique ou par date de péremption (ascendant / descendant).

**Scénario 1 :** _Tous les champs sélectionnés sont valides._
- Étant donné que toutes les valeurs sélectionnées sont correctes, le filtre s'appliquera automatiquement sur la liste ; aucun rafraichissement de la page est nécessaire.

**Remarque :** Il n'y a pas d'autres scénarios car soit la personne sélectionne un filtre, soit elle n'en sélectionne pas. Pour conclure, quoi que l'utilisateur décide, aucune erreur ne peut être causée par celui-ci. 

---

✏️ ** Maquette :**

![ajout](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/09.png)

### US 15 : Barre de recherche

🕤 **Story Points :**

- **Sprint 6 :** 3

---

📌 **Préconditions :**

* **Technique :**
     /
* **US :**
     * US 02

---

🔎 **Détails :**

En tant qu'utilisateur, je veux pouvoir chercher un aliment plus rapidement en tapant son nom dans la barre de recherche sur la page de la liste des aliments

---

✅ **Critères de validation :**

* Je peux trouver un aliment sur base de son nom dans la liste

---

✏️ **Maquette :**

![ajout](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/09.png)

### US 16 : 

🕤 **Story Points :**

**Sprint 6 :** 1

---

📌 **Préconditions :**

* **Technique :**
     + Le "squelette' de l'application doit être créé.

* **US :**
     + US 01 : Menu d'accueil.

---    

🔎 **Détails :**

En tant qu'utilisateur, je veux pouvoir avoir un bel écran de chargement lorsque j'ouvre l'application

---

✅ **Critères de validation :**

* Lorsque j'ouvre l'application, je tombe sur un écran de chargement conforme à la maquette avant d'arriver sur la page home

---

✏️ **Maquette :**

![loading](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/01.png)

### US 17 : Scan téléphone

🕤 **Story Points :**

**Sprint 6** : 5

---

📌 **Préconditions :**

* **Technique :**
      + TT 3
      + TT 6

* **US :**
     +  US 01 : Menu d'accueil.

 ---  

🔎 **Détails :**

En tant qu'utilisateur, je veux pouvoir scanner un aliment dans le supermarché avec mon téléphone afin d'y afficher les ingrédients en grand.

---

✅ **Critères de validation :**

* Un bouton est disponible sur la page d'accueil pour scanner les ingrédients.
* Je peux scanner le code barre du produit avec l'appareil photo de mon téléphone.
* La liste des ingrédients du produit s'affiche.

### US 18: Création d'une vidéo marketing

🕤 **Story Points :**

**Sprint 6** : 2 

---

📌 **Préconditions :**  

* **Techniques** :
  - Aucune.

* **US** :
  - Nous avons réalisé une quantité suffisante afin d'obtenir une présentation cohérente.

---    

📋 **Details :**

En tant qu'utilisateur, je veux pouvoir être teasé par l'application et en savoir plus à l'aide d'une vidéo de présentation.

---

🔍 **Critères de validation :**

* Une vidéo est disponible sur youtube via ce lien : ...

### US 19: Paramètres

🕤 **Story Points :**

- **Sprint 1** : 8.7
- **Sprint 6** : 3

---

📌 Préconditions :

* **Technique** :
     + Le "squelette' de l'application doit être créé.

* **US** :
     + US 01 : Menu d'accueil.
     + US 03 : Menu de navigation.    
     + US 05 : Inscription.
     + US 06 : Connexion à mon compte.      
 
---

🔎 **Détails :** 

En tant qu'utilisateur, je veux pouvoir avoir accès à mon QR code unique ainsi qu'avoir un moyen de me déconnecter de mon compte courant ou de le supprimer.

---

✅ **Critères de validation :**

* Je peux afficher le QR unique correspondant à mon username.
* Je peux me déconnecter via le bouton "Se déconnecter" (non-affiché sur la maquette mais bien présent sur l'application !).
* Je peux afficher mon username courant.
* Je peux supprimer mon compte.

---

📋 **Répartition des tâches :**

- **Eliott Lepage :**
   - Il a ajouté l'activité qui comprend le nom d'utilisateur, son QR code et un bouton de déconnection (réalisé par Maxime Danlee).

- **Mathis Dory :**
   - Il a ajouter un bouton permettant à l'utilisateur de supprimer son compte ainsi que les données qui le comprennent.

---

✏️ ** Maquette :**

![paramètres](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/14.png)

### US 20: PlayStore

🕤 Story Points :

**Sprint 6** : 1

---

📌 **Préconditions :**

* **Technique**:
     + L'application doit être terminée.

* **US**:
     + Aucune.

---

🔎 **Détails :**

En tant qu'utilisateur, je veux pouvoir télécharger l'application SmartFridge sur le PlayStore.

---

✅ **Critères de validation :**

* L'application est disponible sur le PlayStore et est fonctionnelle.

