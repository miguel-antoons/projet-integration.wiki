# US: Ajouts automatique et scan

En tant qu'utilisateur, je veux pouvoir scanner le code barre d'un aliment et que celui-ci s'ajoute automatiquement à ma liste avec les bonnes informations.  

## Description Technique

Pour ce faire, il faut qu'un lecteur de code barre est connecté au Raspberry. Depuis là, le Raspberry envoi les données de ce code barre au serveur web. Ce dernier recherche les informations du produit à l'aide du code barre et ajoute les informations pertinentes à la liste de produits de l'utilisateur. Ces information restent cependant modifiables par l'utilisateur.

## Pré-requis

* La squelette de l'application est créée et fonctionelle,
* Le lecteur de code-barre est prêt pour l'installation,
* Le Raspberry est installé et fonctionnel.

## Critères de validation

* Je peux scanner un produit et celui-ci apparait dans ma liste
* Les informations reprisent par le Scan sont correctes et sont composées du nom, de la quantité et de la date de péremption du produit, les ingrédients et les valeurs nutritionnelles.