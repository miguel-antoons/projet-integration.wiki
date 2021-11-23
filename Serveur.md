# La sécurisation de notre serveur en Ligne.

Pour notre projet SmartFridge , nous utilisons un serveur en ligne : 

* L'adresse IPv4 du VPS est : `141.94.206.157`
* Le nom du VPS est : `vps-03e0ff19.vps.ovh.net`

## Identification des risques :

### Une attaque DDoS :

Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.

![Une représentation de l'attaque DDoS](https://www.ovh.com/fr/files/IlluZombie.png)

**Solution :**

_1. Mise en place de  pare-feux pour des attaques d'application sophistiquée_ <br>
_2. Pour notre part, nous avons une couverture [ANTI-DDoS](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer._

### Une attaque (Brute Force) sur le mot de passe :

Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles.
Cette méthode est en général considérée comme la plus simple concevable. Elle permet de casser tout mot de passe en un temps fini indépendamment de la protection utilisée, mais le temps augmente avec la longueur du mot de passe. 

**Solution :** 

_1. La meilleure des solutions est de ne plus utiliser de mot de passe, mais l'authentification par clé_ <br>
_2. Utilisation de mots de passe robustes_ <br>
_3. Utiliser la plus grande gamme de symboles et de caractères possibles_ <br>
_4. Éviter l’emploi de mots communs_ <br>
_5. Limitation temporelle des connexions(Fail2Ban)_ 

### Attaque sur un port non-utilisé :

Durant la configuration de nos VPS nous utilisons différents services qui nécessitent l'utilisation de ports spécifiques pour leurs utilisations.
Les ports qui n'ont pas utilités devront être fermés afin d'éviter des attaques sur ces ports non-utiliser.

**Solutions :**

_1. Vérifier quelle sont les ports ouverts de nos VPS (netstat -taupe |grep LISTEN)_ <br>
_2. N'utiliser que les ports nécessaires aux services _

### Usurpation d'identité  :

L'usurpation d'identité est un type de cyberattaque qui emploie de diverses manières la falsification d'identité (spoof).
C'est pour cela que nous utilisons toute connexion à notre VPS en SSH pour notre confidentialité, intégrité et authentification.

**Solutions :**

_1. Connexion SSH au VPS (Obligatoire)_ <br>
_2. Désactiver l’authentification par mot de passe_ <br>
_3. Protéger votre clé privée par une passphrase._



## Mesure prise pour la sécurisation de notre serveur en ligne :