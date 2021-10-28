# Back-end

Pour le back-end, nous avons opté pour Flask. Flask servira comme lien entre la base de données et le front-end. Ceci est fait à l'aide de différents API. Notre back-end est strucuturé comme suit :

* Le fichier principal est l'**app.py**. c'est là que l'insftance Flask sera créé et que notre back-end sera parametré. C'est le point de démarrage du back-end.
* Les API sont divisés dans plusieurs fichiers. Chaque route est donc isolé dans un fichier. Ces fichiers se trouvent dans le dossier **api** se trouvant dans le même dossier que l'**app.py**. Cette structure est possible à l'aide de blueprints qui permet de passer l'instance flask à des sous dossiers.
* Pour chaque méthode d'API (i.e. GET, POST, PUT, ...) une (ou plusieurs) fonction(s) est créé. Ceci implique que depuis la fonction principale contenant la route de l'api, une fontion est appelé pour chaque API.

Pour le développement, nous utilisons le se rveur de développement par défaut proposé par Flask. Pour le déploiement, nous utiliserons Gunicorn en tant que serveur Flask.

Le front-end va donc effectuer des requêtes un VPS. Sur ce vps, l'instance Flask que nous avons conçu va traiter ces demandes. Dans le cas où le front-end demande d'enregistrer des données, Flask va ajouter ce données dans la base de données. Si par contre le front-end fair une requête pour obtenir des données, Flask se chargera d'aller chercher ses données dans la base de données et de les envoyer au front-end.