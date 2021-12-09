# Sécurisation du serveur Ngninx

Pour notre projet SmartFridge , nous utilisons un serveur WEB Nginx sous forme de conteneur docker.

`* Ce conteneur répondras aux requêtes de l'extérieur HTTP et HTTPS.`

## identification des risques

### 1. Une attaque DDoS :

Une attaque DDoS consiste à envoyer de multiples requêtes à la ressource Web attaquée dans le but d'entraver la capacité du site Internet à gérer les requêtes et bloquer son fonctionnement. Cela serais catastrophique pour notre application SmartFridge les utilisateurs ne pourrait accéder à leurs informations.

**Solution :**

> 1. Pour notre part, nous avons une couverture [anti-DDos](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer. 
> 2. Déployer des pare-feux pour des attaques d'application sophistiquées

### 2. Sensitive Data Exposure

Cette vulnérabilité se produit lorsque des données sensibles comme des mots de passes, des informations personelles ou autres types de données sensibles se retrouvent exposées de manière non sécurisée. Afin de contrer cela, un chiffrement est nécessaire.

**Solution :**

> 1. Donnée un accès précis pour la base de données
> 2. Assurez-vous de chiffrer toutes les données sensibles au repos. 
> 3. Stockez les mots de passe à l'aide de fonctions de hachage adaptatives et salées puissantes


### 3.  Broken Access Control

Cette attaque se produit lorsque les permissions données aux utilisateurs sont mal configurées. Cela peut conduire à un accès aux comptes d'autres utilisateurs, à une exposition des fichiers sensibles, à la modification des données d'autres utilisateurs, à ma modification des droits d'accès, etc.

**Solution :**
> 1. Autorisations de fichiers
> 2. Sécuriser tout les utilisateurs

### 4. Security Misconfiguration

Se produit lorsque l'on utilise des configurations par défaut non sécurisées, des en-têtes HTTP mal configurées, des configurations incomplètes ou que l'on ne tient pas à jour son application.

**Solution :**
> 1. Mise à jours régulière

### 5.  La communication entre le client et serveur 

Lorsqu'un client communique avec notre serveur les informations échangée peuvent être espionnées (confidentialité) ou modifiées (intégrité).

**Solution :**

> 1. Pour sécuriser la communication entre le serveur et le client, l'utilisation d'HTTPS , avec certificat TLS


## Mise en place de la sécurité sur le serveur WEB

Avant d'effectuer quoi que ce soit nous effectuons des mises à jour des paquets, très souvent pour des raisons de sécurité. Le maintien à jour de votre distribution est donc un point capital pour sécuriser le serveur WEB.

Cette mise à jour passera par deux étapes.

La mise à jour de la liste des paquets :

> * sudo apt-get update

La mise à jour des paquets eux-mêmes :

> * sudo apt-get upgrade

Cette opération est à effectuer régulièrement afin de conserver un système à jour.


### HTTPS

Pour sécuriser la communication entre le serveur et le client, l'utilisation d'HTTPS est indispensable. Pour ça, il faut que le port écoute uniquement sur le port 443 et non plus sur le port 80. Ensuite, à l'aide de certbot et d'un certificat venant de "Let's Encypt" il faut générer et renouveler régulièrement le certificat SSL. Dans la configuration de NginX on s'assure qu'on utilise bien le port 443 et on spécifie ou trouver les fichiers pour la certification et le chiffrement SSL. Enfin, on spécifie quelles versions de SSL/TLS utiliser. 

TEST DU CERTIFICATS : 

> * SSL Labs logo
> * Home Projects Qualys Free Trial Contact

![TEST QUALYS](https://media.discordapp.net/attachments/692057429143453706/917539866647076884/unknown.png)
![TEST QUALYS 1](https://media.discordapp.net/attachments/692057429143453706/917539957680250930/unknown.png)

*  www.immuniweb.com
* https://www.immuniweb.com/ssl/smartfridge.online/GtvpUI2Q/

![immuweb](https://media.discordapp.net/attachments/692057429143453706/917540582182752346/unknown.png)
![immuweb1](https://cdn.discordapp.com/attachments/692057429143453706/917540921711681606/unknown.png)
![immuweb 3](https://media.discordapp.net/attachments/692057429143453706/917541174980526080/unknown.png)

### CONFIGURATION NGINX

1. la version du serveur Nginx est cachée

![version nginx cachée](https://media.discordapp.net/attachments/692057429143453706/918424127017209886/unknown.png)

2. Protection d'en têtes HTTP : 

* Attaque de détournement de clic
> add_header X-Frame-Options "SAMEORIGIN";
* Protection X-XSS (protection X-XSS pour atténuer les attaques de script intersite.)
> add_header X-XSS-Protection "1; mode=block";












