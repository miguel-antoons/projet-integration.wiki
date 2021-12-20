## Contraintes

#### Nécessite un Android, n'est pas disponible sur IOS  

Cela peut paraître absurde, mais notre application mobile nécessite un smartphone et plus particulièrement un Android. Celle-ci est en premier lieu un logiciel, un programme téléchargeable sur smartphone qui comporte un fichier qui est installé puis exécuté par le système d'exploitation du mobile. Ce fichier est codé dans un langage de développement spécifique au mobile :

- `Java ou Kotlin` pour Android : `smartphones` Samsung par exemple.
- `Swift ou Objective C` : appareils `Apple`.

SmartFridge est une application mobile développée en **Kotlin** ; elle _nécessite_ donc un smartphone Android.   

#### Langue de l'application
Deux contraintes linguistiques peuvent être pointées :  
- La version de l'application lors de la défense de projet est uniquement disponible en **français**. C'est pourquoi uniquement les personnes francophones sauront comprendre la totalité des mots et des phrases que composent l'application. C'est effectivement une amélioration qui peut être apportée à SmartFridge.
- L'API qui nous permet d'afficher les ingrédients d'un article via un scan intégré dans l'application (_lien vers l'US_ : [US 17 : Scan téléphone](https://trello.com/c/7XAxYFoy/82-us-17-scan-t%C3%A9l%C3%A9phone)) ne nous permet pas de récupérer des informations autres que celles rédigées en français. Par exemple, elle n'affiche pas les produits rédigés en néerlandais.

#### Obligation de scanner tous ses articles 
Prenons l'exemple d'une personne qui effectue des courses pour un montant total de 300€. Lorsque celle-ci devra introduire l'entièreté des ses articles dans son frigo et/ou armoire, c'est des centaines d'articles qui doivent être scannés un par un afin d'être enregistrés dans l'application.

- `Perte de temps` considérable lorsqu'il s'agit de scanner une grande quantité d'articles.
- Ce n'est pas `user-friendly`.

#### Négligence des enfants
- Les enfants n'auront peut-être pas toujours le réflexe de scanner le produit lorsqu'il sorte celui-ci du frigo.

#### Ingrédients et date de péremption
- La date de péremption des aliments doit être rentrée à la main. Les ingrédients sont affichés dans l'application uniquement si la personne à scanner le produit. La possibilité d'introduire manuellement des ingrédients n'est pas possible.


#### Contraintes côté serveur 
- Un seul serveur est prévu pour l'API, le serveur web et la base de données, si le serveur `crash`, aucun `backup` ou redirection des clients n'est prévu.
