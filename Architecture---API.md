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
<td>/api/login</td>
<td>GET</td>
<td>JSON</td>
<td>Permet de se connecter et de récupérer les données du client</td>
</tr>

<tr>
<td>/api/food</td>
<td>POST, GET/td>
<td>JSON</td>
<td>POST pour ajouter des produits dans le programme pour un emplacement spécifique. GET pour mettre sa liste à jour.</td>
</tr>

<tr>
<td>/api/food/product_id</td>
<td>PUT, DELETE</td>
<td>JSON</td>
<td>Modifier, supprimer un produit</td>
</tr>

<tr>
<td>/api/addUser</td>
<td>POST</td>
<td>JSON</td>
<td>Permet d'ajouter un utilisateur</td>
</tr>

<tr>
<td>/api/email_verfication/email</td>
<td>GET</td>
<td>JSON</td>
<td>Permet de vérifier si l'email existe déjà</td>
</tr>

<tr>
<td>/api/username_verfication/username</td>
<td>GET</td>
<td>JSON</td>
<td>Permet de vérifier si le nom d'utilisateur existe déjà</td>
</tr>

<tr>
<td>/api/users/reset-password/checkemail</td>
<td>PUT</td>
<td>JSON</td>
<td>Permet de vérifier si l'email existe et si oui, envoyer un mail avec un code de vérification</td>
</tr>

<tr>
<td>/api/users/reset-password/checkcode</td>
<td>PUT</td>
<td>JSON</td>
<td>Permet de vérifier le code de vérification</td>
</tr>

<tr>
<td>/api/users/update-password</td>
<td>PUT</td>
<td>JSON</td>
<td>Permet de modifier le password</td>
</tr>

<tr>
<td>/api/temerature/fridge_id</td>
<td>GET, POST</td>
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
<td>/api/environnement</td>
<td>GET</td>
<td>JSON</td>
<td>Récupérer la lumière, l'humidité et la température du frigo</td>
</tr>

<tr>
<td>/api/environnement/temhumlight</td>
<td>PUT</td>
<td>JSON</td>
<td>Ajoute la lumière, l'humidité et la température récupérer grâce au Raspberry</td>
</tr>

<tr>
<td>/api/locations</td>
<td>GET, PUT</td>
<td>JSON</td>
<td>Permet d'ajouter ou modifier la location du Raspberry</td>
</tr>

<tr>
<td>/api/raspberry</td>
<td>POST, PUT, GET, DELETE</td>
<td>JSON</td>
<td>Permet de lier un Raspberry à un utilisateur, de le modifier, de récupérer ou de supprimer les informations de celui-ci</td>
</tr>

<tr>
<td>/api/account</td>
<td>DELETE</td>
<td>JSON</td>
<td>Permet de supprimer toutes les informations d'un utilisateur </td>
</tr>


</body>
</table>




