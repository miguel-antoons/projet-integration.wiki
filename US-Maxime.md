# US 02 : Ajouts et suppressions d'aliments
**:arrow_down_small:**  **Kano :** `Basic`

 🕤 **Story Points :**  

Grâce au logiciel / site web Scrum Poker Online : _[https://www.scrumpoker-online.org/en/](https://www.scrumpoker-online.org/en/)_ nous avons déterminé la vélocité liée à cette User Story, elle s'élève à 4.2 (cette donnée a été calculée lors du Sprint 1).

 📌 **Preconditions :**  

- _Technical:_

  - Le **squelette** de l'application doit être créé.
  - La base de données doit être créée car on y trouve toutes les données correspondants aux aliments.
  
 📋 **Detail :**  

En tant qu'utilisateur, je veux pouvoir ajouter manuellement un aliment à la liste de mon application (en entrant le code barre) afin de l'enregistrer dans le système. Je veux également avoir la possibilité de le supprimer. 

Lors de l'ajout du produit, plusieurs informations sur celui-ci seront également rajouté à la base de données. Si le produit ne possède pas de code barre, le client pourra rajouter manuellement les différentes informations  du produit (nom, quantité, catégorie, ingrédients, ...). Le nom et la catégorie sera obligatoire.

Un bouton + se trouvera à côté du frigo où l'on veut enregistrer le produit.

Information du produit :
- La quantité  
- la catégorie  
- La date de péremption (si le client l'a indiqué dans l'application)
- les ingrédients (récupéré grâce au code barre et une api)
- les valeurs nutritionnelles (récupéré grâce au code barre et une api)
> -Énergie  
> -Matières grasses  
> -Glucides  
> -Protéines  
> -Sel  



 🔍 **Critère de validation :**
  
- Je peux ajouter ou supprimer un produit manuellement grâce au code barre.
- Je peux ajouter ou supprimer un produit qui n'a pas de code barre en rentrant les données manuellement
- Lorsque j'ajoute manuellement un produit on me demande d'entrer la catégorie du produit.
- Lorsque je scan automatiquement un produit, il reçoit la catégorie appropriée.
- Je peux cliquer sur une icône + afin d'ajouter l'aliment désiré
- Je peux entrer le code barre, nom, la quantité et la date de péremption de cet aliment
- Je peux visionner la liste de tous mes aliments
- Je peux cliquer sur - afin de supprimer un élément ou diminuer la quantité de l'aliment

**Tâches technique :**   
- Communication entre l'application et la base de données 
- Api mise en place 
- Sécurité de l'api avec des Tokens
   
👷 **Maquette :**   
<img src="https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/09.png" width="300">
