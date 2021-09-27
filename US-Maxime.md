# US 02 : Ajouts et suppressions d'aliments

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