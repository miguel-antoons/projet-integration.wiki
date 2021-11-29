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

### 3. Erreurs de configuration du contrôle d'accès

Les ​​niveaux de contrôle d'accès ACL vous aident à accorder différentes catégories d'accès aux utilisateurs de vos applications Web. Les membres de votre équipe devraient normalement avoir plus d'accès à vos applications Web que les utilisateurs généraux. En dehors de votre équipe, personne n'a d'activité accéder aux données sensibles sur vos applications Web.

**Solution :**
> 1.constamment examiner vos ACL pour vous assurer que toutes les parties utilisant vos applications Web ont le bon niveau d'accès. Donnez la priorité à l'accès à vos actifs les plus précieux pour éloigner les intrus. 

### 4.   Erreurs de configuration du logiciel

Des erreurs de configuration sur le back-end pourraient entraîner un dysfonctionnement du front-end, exposant ainsi vos informations sensibles.

**Solution :**
> 1. bien vérifier les API et ce quelle retourne

### 5.Broken Access Control

Le contrôle d'accès existe pour garantir ce que l'utilisateur authentifié est autorisé à faire.


**Solution :**
> 1. Refuser par défaut sauf les ressources publiques.
> 2. Limitez le taux d'accès à l'API pour réduire l'impact des attaques automatisées.
