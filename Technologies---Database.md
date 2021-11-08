# Base de Données

Pour la base de données, nous avons décidés d'utiliser MongoDB. MongoDB est une base de données de type "no-sql" ce qui, en d'autres mots, veut dire non-relationelle. Elle fonctionne avec des fichiers JSON-like. Ceci veut non seulement dire que c'est plus simple à intégrer avec un langage de programmation par rapport aux bases de données "sql", mais également que c'est une base de données très flexible. MongoDB permet également une meilleure évolutivité.  
  
MongoDB est aussi réputé pour sa fiabilité. En effet, la fiabilité et la disponibilité sont une partie intégrale des bases de données "no-sql" et donc, MongoDB. Enfin, MongoDB permet de faire des changements au schéma sans devoir interrompre la base de données. Cet avantage permet de faire des changements sans que l'utilisateur soit interrompu et apporte donc une meilleure expérience avec soi.

## Justification de MongoDb pour notre application : 

### MongoDb 

* Les bases de données NoSQL sont conçues pour gérer les besoins dynamiques des applications mobiles. Les bases de données NoSQL n'utilisent pas de schémas fixes.

> exemple : l'ajout d'utilisateurs personnages ne nécessite pas que les développeurs apportent des modifications drastiques à la base de données. Le développeur ajouterait simplement à la base de données plutôt que de modifier un schéma existant.

* Une base de données de documents JSON sans schéma, connue pour sa flexibilité et son évolutivité.

Pourquoi MongoDB pour notre application ?

Nous n'avons pas besoins de relationnelle puisque 

* Les module python pour MongoDB ont été facile à intégrer avec Flask
* Les API pour des requêtes GET sont plus facile à écrire.
* Le fait que notre code définit les schémas , cela permet à notre application de pouvoir traiter des données sans ce soucier de ce qu'il y à derrière (l'évolutivité ).
* L'envie d'apprendre le langage NoSql MongoDB






## Sources

* https://www.mongodb.com/compare/mongodb-mysql
* https://www.knowi.com/blog/mongodb-vs-sql/
* https://www.mongodb.com/advantages-of-mongodb
* https://www.it-swarm-fr.com/fr/python/comment-puis-je-utiliser-mongodb-avec-flask/828779164/