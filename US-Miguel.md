# US: Ajouts automatique et scan

**En tant qu'utilisateur, je veux pouvoir scanner le code barre d'un aliment et que celui-ci s'ajoute automatiquement à ma liste avec les bonnes informations.**  

## 📋 Description Technique

Pour ce faire, il faut qu'un lecteur de code barre est connecté au Raspberry. L'utilisateur doit alors pouvoir scanner un code barre en le plaçant devant le lecteur, sans devoir appuyer sur un bouton. Depuis là, le Raspberry envoi les données de ce code barre au serveur web à l'aide d'une API. Cet API doit envoyer le code barre et la quantité au serveur web.  
Le serveur web va ensuite rechercher (en utilisant l'API https://world.openfoodfacts.org/api/v0/product/<code-barre>.json) le nom, les ingrédients et la valeur nutritionelle du produit à l'aide du code barre et ajoute ces informations à la base de données. Ces produits doivent bien sûre être liés à l'utilisateur en question. Certaines informations doivent être modifiables par l'utilisateur. Les informations modifiables sont : 
  
* Nom
* Quantité
* Date de Péremption
* La catégorie
* L'emplacement du produit

Enfin, l'utilisateur doit pouvoir entrer la date de péremption du produit scanné à l'aide de l'application.

## 📌 Pré-requis

* La squelette de l'application est créée et fonctionelle : la liste de produit doit être construite et peut faire des appels d'api à la base de données,
* Le lecteur de code-barre est prêt pour l'installation,
* Un serveur web de développement doit être disponible,
* Une version de développement de la base de données est disponible,
* Le Raspberry est installé et fonctionnel.

## 🔍 Critères de validation

* Je peux scanner un produit à l'aide du Raspberry et celui-ci apparait dans ma liste, sur l'application,
* Lorsque un prduit a été scanné par le Raspberry le nom, les ingrédients et la valeur nutritionelle est ajouté à la lsite des produits dans l'application, 
* Lorsque un produit est ajouté à la liste de produits dans l'application, les champs nom, quantité et date de péremption restent modifiables,
* Lorsque un produit n'est pas ajouté dans la liste, l'application notifie l'utilisateur de cert événement,
* Lorsque une erreur se produit avec le code barre (code barre ilisible, produit scanné n'est pas retrouvé, ...) le raspberry n'envoi rien au serveur web et rien ne se passe au niveau de l'application.

## 👷 Maquette

[[img/UML-Project.png]]

## ✅ Tâches Techniques

* Connecter le lecteur de code barre au Raspberry,
* Configurer le lecteur de code barre pour que le Raspberry peut l'interpreter,
* Coder l'API qui envoi la quantité et le code barre au serveur web,
* Écrire le code utilisant l'api qui récupère les informations du produit à l'aide du code barre,
* Écrire le code qui ajoute les données à la base de données.
