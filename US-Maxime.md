# US 02 : Ajouts et suppressions d'aliments
**:arrow_down_small:**  **Kano :** `Enthousiaste`

 🕤 **Story Points :**  

Grâce au logiciel / site web Scrum Poker Online : _[https://www.scrumpoker-online.org/en/](https://www.scrumpoker-online.org/en/)_ nous avons déterminé la vélocité liée à cette User Story, elle s'élève à 3.8 (cette donnée a été calculée lors du Sprint 1).

 📌 **Preconditions :**  

- _Technical:_

  - Le **squelette** de l'application doit être créé.
  - La base de données doit également être créée car on y trouve toutes les données correspondants aux aliments.
  - La user story US01 : _ajouts et suppressions d'aliments_ doit être terminée.
  - La user story US03 : _ajout automatique et scan_ doit être terminée.
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir trier ma liste d'aliments par catégorie ( produits laitiers, viandes, fruits, légumes, ...), par ordre alphabétique ou par date de péremption.

>Les aliments scannés ou manuellement introduits dans l'application se retrouveront sur une page à cet effet. Une large section / bouton sera situé en haut de la page juste au dessus de la liste des aliments. L'état par défaut du bouton sera 'default'. Lorsque l'utilisateur clique sur ce bouton, plusieurs catégories de filtre lui seront proposées. Voici les différentes catégories :
>- Date de péremption
>- Fruits
>- Légumes
>- Viandes
>- Produits laitiers 
>- Sauces
>- Boissons
>- ... 
>
>
> Lorsque le choix a été effectué par l'utilisateur, un tri sera effectué en fonction de ce même choix.
>
> **Important** : Lorsque l'utilisateur introduit un produit manuellement, il devra encoder la catégorie associée au produit. 

 🔍 **Critère de validation :**
  
- Je peux trier mes produits par leur date de péremption ascendante et descendante.
- Je peux trier par ordre alphabétique ascendant ou descendant.
- Je peux trier par catégorie.
- Lorsque j'ajoute manuellement un produit on me demande d'entrer la catégorie du produit.
- Lorsque je scan automatiquement un produit, il reçoit la catégorie appropriée.

👷 **Maquette :**

En cours de réalisation !

>#### **API :**
> 
>| Description | Chemin | Méthode | Input | Output |
>| --------- | ------------- | ------------- | ------------- | ------------- | 
>| A définir |A définir | A définir |A définir| A définir |
>| A définir |A définir| A définir | A définir | A définir |
En tant qu'utilisateur, je veux pouvoir ajouter manuellement un aliment à la liste de mon application (en entrant le code barre). Je veux également avoir la possibilité de le supprimer.

Lors de l'ajout du produit, plusieurs informations sur celui-ci seront également rajouté à la base de données. Si le produit ne possède pas de code barre, le client pourra rajouter manuellement les différentes informations  du produit (nom, quantité, ingrédients, ...)

Information du produit :
- La quantité
- La date de péremption (si le client l'a indiqué dans l'application)
- les ingrédients (récupéré grâce au code barre et une api)
- les valeurs nutritionnelles (récupéré grâce au code barre et une api)
> -Énergie  
> -Matières grasses  
> -Glucides  
> -Protéines  
> -Sel  