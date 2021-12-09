# Sécurisation du serveur Backend Flask

Pour notre projet SmartFridge , nous utilisons un serveur backend Flask sous conteneur docker : 

> * Ce serveur backend Flask est directement connectée au serveur Nginx avec uWSGI.

## identification des risques

### 1. Une attaque DDoS :

Une attaque DDoS consiste à envoyer de multiples requêtes à la ressource Web attaquée dans le but d'entraver la capacité du site Internet à gérer les requêtes et bloquer son fonctionnement. Cela serais catastrophique pour notre application SmartFridge les utilisateurs ne pourrait accéder à leurs informations.

**Solution :**

> 1. Pour notre part, nous avons une couverture [anti-DDos](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer. 
> 2. Déployer des pare-feux pour des attaques d'application sophistiquées

### 2. Injection de données

L'injection de données est l'utilisation de requêtes vers pirater votre application web serveurs. Les cyber-attaquants lancent une requête à votre système pour récupérer des données sensibles. En l'absence de mesures en place pour vérifier l'origine et l'authenticité de la requête, votre système traite aveuglément la requête et fournit les informations demandées aux attaquants. 

**Solution :**
> 1. S'assurer que Flask n'acceptent ou ne traitent pas les entrées de sources non autorisées et non vérifiées. De cette façon, les demandes provenant de sources non vérifiées seront bloquées ou sans surveillance.

### 3.   Erreurs de configuration du logiciel

Des erreurs de configuration sur le back-end pourraient entraîner un dysfonctionnement du front-end, exposant ainsi vos informations sensibles.

**Solution :**
> 1. bien vérifier les API et ce quelle retourne

### 4.Broken Access Control

Le contrôle d'accès existe pour garantir ce que l'utilisateur authentifié est autorisé à faire.


**Solution :**
> 1. Refuser par défaut sauf les ressources publiques.
> 2. Limitez le taux d'accès à l'API pour réduire l'impact des attaques automatisées.
> 3. Mise en place de JWT

## Mise en place de la sécurité sur l'environnement Flask :

1. HTTPS

FLASK est une application qui n'a pas de contact direct vers l'extérieur .
Certificats auto-signés

Nous avons     Pour exécuter la fonctionnalité https ou l'authentification SSL dans l'application flask, vous devez d'abord installer "pyOpenSSL" python en utilisant:

* pip install pyopenssl

> générer des certificats auto-signés , un nouveau certificat cert.pemavec sa clé privée correspondante dans key.pem, avec une période de validité de 365 jours.

* openssl req -x509 -newkey rsa:4096 -nodes -out cert.pem -keyout key.pem -days 365

* Copiez 'cert.pem' et 'kem.pem' générés dans flask

> liens avec le certificat autosignée

* Ajoutez ssl_context = ('cert.pem', 'key.pem') dans app.run ()

2. JWT

Pour la sécurisation de nos API FLASK utilisant des données sensible nous avons mis en place des JSON Web Token (JWT) .

* L'utilisateur de l'application smartfridge se connecte à son compte avec mot de passe et utilisateurs
* Le serveur génère un jeton JWT avec une clée secrète + signatures
* Le serveur envoie le jeton JWT à l'application 
* L'application envoie le jeton JWT pour une ressource avec des informations secrète
* Le serveur vérifie la signature du jeton JWT et récupère les informations du token
* Envoie la réponses au client (Jeton Accepter/Refuser)







