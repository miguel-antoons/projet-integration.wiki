# Contraintes

### Nécessite un Android, n'est pas disponible sur IOS

### Partie spécifique : scan d'un produit afin d'en obtenir la liste des ingrédients.
- L'API nous permet uniquement d'afficher des articles rédigés en français. Par exemple, elle n'affiche pas les produits rédigés en néerlandais.

### Obligation de tout scanner lors du retour des courses
- Perte de temps, non user-friendly
- Si jamais la personne en question effectue des courses pour un montant de 300€ ? Il faudrait passer beaucoup de temps à scanner tous les articles.

### Négligence des enfants
- Les enfants n'auront peut-être pas toujours le réflexe de scanner le produit lorsqu'il sorte celui-ci du frigo.

### Ingrédients et date de péremption
- La date de péremption des aliments doit être rentrée à la main. Les ingrédients sont affichés dans l'application uniquement si la personne à scanner le produit, il ne peut pas rentrer les ingrédients manuellement.


### Contraintes serveur 
- Un seul serveur est prévu pour l'api, le serveur web et la base de données, si le serveur crash, aucun backup ou redirection des clients n'est prévu.

### ...