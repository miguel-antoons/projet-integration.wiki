## **US14 : Trier la liste des aliments**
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

✏️ **Maquette :**

<img src="https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/09.png" width="300">
