# Sécurisation du serveur Backend Flask

Pour notre projet SmartFridge , nous utilisons un serveur backend Flask sous conteneur docker : 

> * Ce serveur backend Flask est directement connectée au serveur Nginx avec uWSGI.

## identification des risques

### 1. Une attaque DDoS :

Une attaque DDoS consiste à envoyer de multiples requêtes à la ressource Web attaquée dans le but d'entraver la capacité du site Internet à gérer les requêtes et bloquer son fonctionnement. Cela serais catastrophique pour notre application SmartFridge les utilisateurs ne pourrait accéder à leurs informations.

**Solution :**

> 1. Pour notre part, nous avons une couverture [anti-DDos](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer. 
> 2. Déployer des pare-feux pour des attaques d'application sophistiquées

## 2. 



