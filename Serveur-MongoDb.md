# La sécurisation de notre base de données

Pour notre projet SmartFridge , nous utilisons une base de données MongoDB  : 

> * Cette base de données ne réponds qu'aux requêtes locales donc pas accès à l'extérieur.

## Identification des risques :

###  1 – Abus de privilège excessif 

Lorsque les utilisateurs (ou les applications) ont des privilèges d'accès à une base de données excédant les exigences de 
leur fonction professionnelle, ils peuvent abuser de ces privilèges à des fins malveillantes. Par exemple les utilisateurs pour la base de données de température ne peut pas mettre à jour la base de données nourritures.

Principe : la confidentialité

Seules les personnes autorisées ont accès aux données qui leur sont réservées.

Solution :

1.  Élimination des droits excessifs
2.  Des meilleures Gestions des droits utilisateurs 

### 2 - Exploitation des systèmes non corrigés ou des bases de données mal configurées pour contourner les contrôles d’accès.

Les bases de données sont souvent vulnérables, non corrigées ou disposent de comptes et d'une configuration 
toujours définis par défaut. L'auteur d'une attaque qui tente d'exploiter la base de données test généralement les 
systèmes sur ces vulnérabilités, ce qui peut entraîner une violation de sécurité.

Solution :

1. Analyse la documentation de la base de données pour détecter les configurations par défaut et les modifier.

### 3 - Vulnérabilités des protocoles de communication des bases de données 

Un nombre croissant de vulnérabilités de sécurité sont identifiées dans les protocoles de communication des bases de 
données conçues par tous les fournisseurs de bases de données.

Solution : 

1. utiliser des protocoles de communications sécuriser.

## Mise en place de la sécurité sur la base de données MongoDB

Avant d'effectuer quoi que ce soit nous effectuons des mises à jour des paquets, très souvent pour des raisons de sécurité. Le maintien à jour de votre distribution est donc un point capital pour sécuriser notre base de données.

Cette mise à jour passera par deux étapes.

La mise à jour de la liste des paquets :

> * sudo apt-get update

La mise à jour des paquets eux-mêmes :

> * sudo apt-get upgrade

Cette opération est à effectuer régulièrement afin de conserver un système à jour.



### 1. Crypter la communication 

Les données cryptées sont difficiles à interpréter, et peu de hackers sont capables de les déchiffrer avec succès. Configurez MongoDB pour utiliser TLS / SSL pour toutes les connexions entrantes et sortantes. Utilisez TLS / SSL pour chiffrer la communication entre les composants mongod et mongos d'un client MongoDB ainsi qu'entre toutes les applications et MongoDB

### 2. Limiter l'exposition réseau

Pour limiter l'exposition réseau, assurez-vous que MongoDB fonctionne sur un réseau sécurisé. Les administrateurs doivent autoriser uniquement les clients approuvés à accéder aux interfaces réseau et aux ports sur lesquels des instances MongoDB sont disponibles.

Notre base de données ne répond qu'aux requêtes localhost .

Exemple : Autoriser les requêtes venant du serveur Backend uniquement.


### 3. Vérification des comptes et bases de données par défaut 

Lorsque vous créez une base de données dans MongoDB dont l'authentification n'est pas activée, l'utilisateur a tous les privilèges et rôles sur cette base de données, vous avez même accès à la base de données à distance si le pare-feu n'a pas le port 27017 bloqué.

MongoDB fournit deux bases de données par défauts (admin,local) : 

admin : cette base de données d'administration est de stocker les collections système et les données d'authentification et d'autorisation des utilisateurs, qui incluent les noms d'utilisateur, mots de passe et rôles de l'administrateur et de l'utilisateur. L'accès est limité uniquement aux administrateurs, qui ont la possibilité de créer, mettre à jour et supprimer des utilisateurs et attribuer des rôles.

local : une base de données réservée utilisée pour stocker les métadonnées du processus de réplication et d'autres données associées.

**De base sur MongoDB , l'authentification n'est pas activer et aucuns utilisateurs n'est crée donc n'importe qui pourrait utiliser les données donc les premières taches est la création de rôles , utilisateurs approprier.**


A FAIRE : 

### 1. Appliquer le contrôle d'accès et l'authentification 

Pour chaque base de données ou collections un utilisateur + mot de passe fort définis est placer .
 l'authentification nécessite que tous les utilisateurs fournissent des informations d'identification valides avant de pouvoir se connecter au serveur de base de données.

### 2. Configurer le contrôle d'accès basé sur le rôle .

Plutôt que de fournir un accès complet à un ensemble d'utilisateurs définir l'accès exact à un ensemble de besoins des utilisateurs. Suivez un principe de moindre privilège.

Exemple : 
Un rôle de lecture pour la collection Nourriture , et une autre pour l'écriture de la collection Température.











