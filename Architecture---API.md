# API

Sur cette page vous retrouvez la description de nos API (ressources, endpoints, paramètres, réponses, exemples, idéalement réalisée avec un outil adapté ...).

## Ressources

Notre application est conçu pour la sauvegarde : 

* Utilisateur
* Aliment
* Température
* Humidité
* Lumière

***

### Utilisateur API

<table border="1" >
<thead>
<tr>

<th>#</th>

<th>Route</th>

<th>Méthode</th>

<th>Type</th>

<th>  Route complète </th>

<td>Code retour</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td rowspan="2" >/users</td>
<td>GET</td>
<td>JSON</td>
<td rowspan="2" >http://localhost:5000/api/users</td>
<td>200 OK</td>
<td>Obtenez toutes les données des utilisateurs enregistrées</td>
</tr>

<tr>
<td>2.</td>
<td>POST</td>
<td>JSON</td>

<td>201 CREATED</td>
<td>Ajoutez un utilisateur dans la base de données</td>

</tr>

<tr>
<td>3.</td>
<td>users/{email}</td>
<td>GET</td>
<td>JSON</td>
<td>http://localhost:5000/api/users/<email></td>
<td>200 OK</td>
<td>Obtenez les données d'un utilisateur enregistré via son email</td>
</tr>

<tr>
<td>4.</td>
<td>api/users/modifier/{username}</td>
<td>PUT</td>
<td>JSON</td>
<td>http://localhost:5000/api/users/edit/{username}</td>
<td>200 OK</td>
<td>Modifier (mettre à jour) un utilisateur via son pseudo</td>
</tr>

<tr>
<td>5.</td>
<td>api/users/supprimer/{username}</td>
<td>DELETE</td>
<td>JSON</td>
<td>http://localhost:5000/api/users/delete/{username}</td>
<td>200 OK</td>
<td>Supprimer un utilisateur via son pseudo</td>
</tr>

</body>
</table>







<table border="1" >
<thead>
<tr>

<th>#</th>

<th>Route</th>

<th>Méthode</th>

<th>Type</th>

<th>Description</th>

</tr>
</thead>
<body>

<tr>
<td>1.</td>
<td rowspan="2" >/api/login/username/password</td>
<td>GET</td>
<td>JSON</td>
<td>Vérifier si le client se trouve dans la base de données, ainsi que son mot de passe.  
Si oui alors il retourne les données du client, si non alors il retourne un tableau vide.
</td>
</tr>

</body>
</table>



