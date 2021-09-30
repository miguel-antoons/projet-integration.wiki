# US: Ajouts automatique et scan

**En tant qu'utilisateur, je veux pouvoir scanner le code barre d'un aliment et que celui-ci s'ajoute automatiquement à ma liste avec les bonnes informations.**  

## 📋 Description Technique

Pour ce faire, il faut qu'un lecteur de code barre est connecté au Raspberry. L'utilisateur doit alors pouvoir scanner un code barre en le plaçant devant le lecteur, sans devoir appuyer sur un bouton. Depuis là, le Raspberry envoi les données de ce code barre au serveur web à l'aide d'une API. Cet API doit envoyer le code barre et la quantité au serveur web.  
Le serveur web va ensuite rechercher (en utilisant l'API https://world.openfoodfacts.org/api/v0/product/<code-barre>.json) le nom, les ingrédients et la valeur nutritionelle du produit à l'aide du code barre et ajoute ces informations à la base de données. Ces produits doivent bien sûre être liés à l'utilisateur en question. Certaines informations doivent être modifiables par l'utilisateur. Les informations modifiables sont : 
  
* Nom
* Quantité

Enfin, l'utilisateur doit pouvoir entrer la date de péremption du produit scanné à l'aide de l'application.

## 📌 Pré-requis

* La squelette de l'application est créée et fonctionelle,
* Le lecteur de code-barre est prêt pour l'installation,
* Un serveur web de développement doit être disponible,
* Une version de développement de la base de données est disponible,
* Le Raspberry est installé et fonctionnel.

## 🔍 Critères de validation

* Je peux scanner un produit et celui-ci apparait dans ma liste, sur l'application,
* Les informations reprisent par le scan sont correctes et sont composées du nom, de la quantité, les ingrédients et les valeurs nutritionnelles,
* Les champs nom, quantité et date de péremption restent modifiables sur l'application mobile.

## 👷 Maquette

