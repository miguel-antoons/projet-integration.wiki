# User Stories
## **US01 : Ajouts et suppressions d'aliments**
  
  **:arrow_down_small:**  **Kano :** `Basique`
  
 📌 **Preconditions :**  

- _Technical:_

  - Le "squelette" de l'application mobile doit être configuré.
  - Aucune user story ne doit être terminée afin de mener à bien celle-ci.
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir ajouter manuellement un aliment à la liste de mon application.    
Je veux également avoir la possibilité de le supprimer.


 🔍 **Critère de validation :**
  
- Je peux cliquer sur une icône **+** avant d'ajouter l'aliment désiré.
- Je peux entrer le nom, la quantité et la date de péremption de cet aliment.
- Je peux visionner la liste de tout mes aliments.
- Je peux cliquer sur **-** afin de supprimer un élément ou diminuer la quantité de l'aliment.
- Je peux modifier les données d'un aliment en cliquant sur celui-ci.

## **US02 : Sauvegarde des aliments**

**:arrow_down_small:**  **Kano :** `Basique`

 📌 **Preconditions :**  

- _Technical:_

  - La base de données doit être configurée.
  - La user story US01 : _ajouts et suppressions d'aliments_ doit être terminée. 
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir visualiser la liste des aliments que j'ai rajouté et je veux qu'elle soit sauvegardée en temps réel même si je me déconnecte et reconnecte plus tard.


 🔍 **Critère de validation :**
  
- Je peux quitter ma session et revenir dessus et constater que ma liste n'a pas bougée.

## **US03 : Ajouts automatique et scan**

**:arrow_down_small:**  **Kano :** `Performance`

 📌 **Preconditions :**  

- _Technical:_

  - Le "squelette" de l'application doit être créé.
  - Obtention du scanner.
  - Le scanner doit également être fonctionnel.
  - Aucune user story ne doit être terminée afin de mener à bien celle-ci.
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir scanner le code barre d'un aliment et que celui-ci s'ajoute automatiquement à ma liste avec les bonnes informations.


 🔍 **Critère de validation :**
  
- Je peux scanner un produit et celui-ci apparaît dans ma liste
- Les informations reprisent par le scan sont correctes et sont composées du nom, de la quantité et de la date de péremption du produit, les ingrédients et les valeurs nutritionnelles.


