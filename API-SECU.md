# Sécurisation de l'api
## Identification des risques 
Le risque principal est qu'un utilisateur récupère les données d'un autre utilisateur grâce à l'API. Par exemple une personne rentre l'api "/api/food/Mike", il va récupérer toutes les informations de l'utilisateur Mike. 

## Solutions
Nous avons résolu ce problème grâce à un système d'authentification de token. Par exemple à la place d'utiliser l'api "/api/food/Mike", nous utilisons l'api "/api/food" et on connait l'utilisateur grâce au token. Le token contient également un système de signature pour garantir que celui-ci lui appartient.

