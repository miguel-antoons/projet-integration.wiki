# API

Pour notre projet, nous utiliserons des API pour assurer l'échange de données entre le font-end et la base de données. On retrouve nottement des API pour les fonction suivantes : 
* échange de données sur le produits,
* échange de données utlisateurs,
* échange de données provenant du frigo (humidité, température, luminosité),

### API

<table border="1" >
<thead>

<th>Route</th>
<th>Méthode</th>
<th>Type</th>
<th>Description</th>

</thead>

<body>

<tr>
<td>/api/users/id</td>
<td>GET, POST, PUT, DELETE</td>
<td>JSON</td>
<td>Obtenez des inforamtions sur un utilisateur</td>
</tr>

<tr>
<td>/api/login/</td>
<td>POST, GET</td>
<td>JSON</td>
<td>Peremttre un login dans le programme</td>
</tr>

<tr>
<td>/api/signIn/</td>
<td>POST, GET</td>
<td>JSON</td>
<td>Enregistrer un utilisateur dans la base de données à l'aide d'un formulaire d'inscription</td>
</tr>

<tr>
<td>/api/food/fridge_id</td>
<td>POST, GET, PUT, DELETE</td>
<td>JSON</td>
<td>Enregistrer, modifier, supprimer ou mettre à jour des produits dans le programme pour un frigo spécifique</td>
</tr>

<tr>
<td>/api/temerature/fridge_id</td>
<td>POST, GET</td>
<td>JSON</td>
<td>Enregistrer, récupérer les informations sur la température d'un frigo spécifique</td>
</tr>

<tr>
<td>/api/light/fridge_id</td>
<td>POST, GET</td>
<td>JSON</td>
<td>Enregistrer, récupérer les informations sur la luminosité d'un frigo spécifique</td>
</tr>

<tr>
<td>/api/addFood</td>
<td>POST</td>
<td>JSON</td>
<td>Ajouter un aliment à la liste d'un utilisateur</td>
</tr>


</body>
</table>




