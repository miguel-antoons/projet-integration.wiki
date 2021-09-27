## User Stories
### **US01 : Ajout et suppression d'aliments**
  
  **:arrow_down_small:**  **Kano :** `Basique`  

 🕤 **Story Points :**  

> To be determined !

 📌 **Preconditions :**  

- _Technical:_

  - Le **squelette** de l'application mobile doit être configuré.
  - Aucune user story doit être terminée afin de mener à bien celle-ci.
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir ajouter manuellement un aliment à la liste de mon application.    
Je veux également avoir la possibilité de le supprimer.


 🔍 **Critère de validation :**
  
- Je peux cliquer sur une icône **+** avant d'ajouter l'aliment désiré.
- Je peux entrer le nom, la quantité et la date de péremption de cet aliment.
- Je peux visionner la liste de tout mes aliments.
- Je peux cliquer sur **-** afin de supprimer un élément ou diminuer la quantité de l'aliment.
- Je peux modifier les données d'un aliment en cliquant sur celui-ci.

### **US02 : Sauvegarde des aliments**

**:arrow_down_small:**  **Kano :** `Basique`

 🕤 **Story Points :**  

> To be determined !

 📌 **Preconditions :**  

- _Technical:_

  - La **base de données** doit être configurée.
  - La user story US01 : _ajouts et suppressions d'aliments_ doit être terminée. 
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir visualiser la liste des aliments que j'ai rajouté et je veux qu'elle soit sauvegardée en temps réel même si je me déconnecte et reconnecte plus tard.


 🔍 **Critère de validation :**
  
- Je peux quitter ma session et revenir dessus et constater que ma liste n'a pas bougée.

### **US03 : Ajout automatique et scan**

**:arrow_down_small:**  **Kano :** `Performance`

 🕤 **Story Points :**  

> To be determined !

 📌 **Preconditions :**  

- _Technical:_

  - Le **squelette** de l'application doit être créé.
  - Obtention du scanner.
  - Le **scanner** doit également être fonctionnel.
  - Aucune user story doit être terminée afin de mener à bien celle-ci.
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir scanner le code barre d'un aliment et que celui-ci s'ajoute automatiquement à ma liste avec les bonnes informations.


 🔍 **Critère de validation :**
  
- Je peux scanner un produit et celui-ci apparaît dans ma liste
- Les informations reprisent par le scan sont correctes et sont composées du nom, de la quantité et de la date de péremption du produit, les ingrédients et les valeurs nutritionnelles.

### **US04 : Notifications**

**:arrow_down_small:**  **Kano :** `Basique`

 🕤 **Story Points :**  

> To be determined !

 📌 **Preconditions :**  

- _Technical:_

  - Le **squelette** de l'application doit être créé.
  - La user story US01 : _ajouts et suppressions d'aliments_ doit être terminée. 
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir recevoir des notifications lorsqu'un produit approche à la date limite de consommation (par défaut 3 jours ) et le jour même.

 🔍 **Critère de validation :**
  
- Je peux recevoir une notification sur mon téléphone lorsque j'ai un produit dans ma liste qui approche de sa date de péremption.

### **US05 : Trier**

**:arrow_down_small:**  **Kano :** `Enthousiaste`

 🕤 **Story Points :**  

> To be determined !

 📌 **Preconditions :**  

- _Technical:_

  - Le **squelette** de l'application doit être créé.
  - La user story US01 : _ajouts et suppressions d'aliments_ doit être terminée.
  - La user story US03 : _ajout automatique et scan_ doit être terminée.
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir trier ma liste d'aliments par catégorie ( produit laitier, viande, ...), par ordre alphabétique ou par date de péremption.

 🔍 **Critère de validation :**
  
- Je peux trier mes produits par leur date de péremption ascendante et descendante.
- Je peux trier par ordre alphabétique ascendant ou descendant.
- Je peux trier par catégorie.
- Lorsque j'ajoute manuellement un produit on me demande d'entrer la catégorie du produit.
- Lorsque je scan automatiquement un produit, il reçoit la catégorie appropriée.

### **US06 : Paramètres**

**:arrow_down_small:**  **Kano :** `Enthousiaste`

 🕤 **Story Points :**  

> To be determined !

 📌 **Preconditions :**  

- _Technical:_

  - Le **squelette** de l'application doit être créé.
  - La user story US01 : _ajouts et suppressions d'aliments_ doit être terminée.
  - La user story US03 : _ajout automatique et scan_ doit être terminée.
  - La user stroy US03 : _notifications_ doit être terminée.
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir modifier des paramètres de mon app tel que les fréquences des notifications, ( la langue en bonus ) ainsi que mes données personnelles.

 🔍 **Critère de validation :**
  
- Je peux modifier la fréquence des notifications.
- Je peux modifier mes données personnelles.
- Je peux mettre mon application en anglais ou français.

### **US07 : Jummelage**

**:arrow_down_small:**  **Kano :** `Performance`

 🕤 **Story Points :**  

> To be determined !

 📌 **Preconditions :**  

- _Technical:_

  - Le **squelette** de l'application doit être créé.
  - Le **raspberry** doit être prêt et connecté à internet.
  - Aucune user story doit être terminée afin de mener à bien celle-ci.
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir jumeler mon frigo à mon application mobile de manière ultra simple.

 🔍 **Critère de validation :**
  
- To be determined !

### **US08 : Statistiques**

**:arrow_down_small:**  **Kano :** `Enthousiaste`

 🕤 **Story Points :**  

> To be determined !

 📌 **Preconditions :**  

- _Technical:_

  - Le **squelette** de l'application doit être créé.
  - Le **raspberry** doit être connecté à l'application mobile.
  - La user stroy US07 : _jummelage_ doit être terminée.

  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir visualiser quelques statistiques sur mon application tel que la température de mon frigo, l'humidité.

 🔍 **Critère de validation :**
  
- Je peux visualiser l'humidité en direct de mon frigo ainsi que la température.

### **US09 : AppStore**

**:arrow_down_small:**  **Kano :** `Performance`

 🕤 **Story Points :**  

> To be determined !

 📌 **Preconditions :**  

- _Technical:_

  - L'application doit être terminée.
  - Aucune user story doit être terminée afin de mener à bien celle-ci.

  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir télécharger l'application SmartFridge sur l'AppStore.

 🔍 **Critère de validation :**
  
- L'application est disponible sur l'AppStore et est fonctionelle.

### **US10 : PlayStore**

**:arrow_down_small:**  **Kano :** `Performance`

 🕤 **Story Points :**  

> To be determined !

 📌 **Preconditions :**  

- _Technical:_

  - L'application doit être terminée.
  - Aucune user story doit être terminée afin de mener à bien celle-ci.

  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir télécharger l'application SmartFridge sur le PlayStore.

 🔍 **Critère de validation :**
  
- L'application est disponible sur le PlayStore et est fonctionnelle.




