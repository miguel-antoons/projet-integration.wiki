# La sécurisation de notre serveur en ligne.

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

### Attaque sur un port non utilisé :

Durant la configuration du VPS nous utilisons différents services qui nécessitent l'utilisation de ports spécifiques pour leurs utilisations.
Les ports qui n'ont pas utilités devront être fermés afin d'éviter des attaques sur ces ports non utiliser.

**Solutions :**

_1. Vérifier quelle sont les ports ouverts de notre VPS (netstat -taupe |grep LISTEN)_ <br>
_2. N'utiliser que les ports nécessaires aux services_

### Usurpation d'identité  :

L'usurpation d'identité est un type de cyberattaque qui emploie de diverses manières la falsification d'identité (spoof).
C'est pour cela que nous utilisons toute connexion à notre VPS en SSH pour notre confidentialité, intégrité et authentification.

**Solutions :**

_1. Connexion SSH au VPS (Obligatoire)_ <br>
_2. Désactiver l’authentification par mot de passe_ <br>
_3. Protéger votre clé privée par une passphrase._



## Mise en place de la sécurité sur le VPS :

Avant d'effectuer quoi que ce soit nous effectuons des mises à jour des paquets, très souvent pour des raisons de sécurité. Le maintien à jour de votre distribution est donc un point capital pour sécuriser notre VPS. 

Cette mise à jour passera par deux étapes.

* La mise à jour de la liste des paquets :

> sudo apt-get update

* La mise à jour des paquets eux-mêmes :

> sudo apt-get upgrade

Cette opération est à effectuer régulièrement afin de conserver un système à jour.


## 1 . Modifier le port d’écoute par défaut du service SSH

L’une des premières actions à effectuer sur votre serveur est de configurer le service SSH en changeant le port d’écoute. Il est défini sur le port 22 par défaut. 
Par conséquent, les tentatives de piratage de serveurs par des robots cibleront ce port. La modification de ce paramètre à l’aide d’un autre port est une mesure simple pour renforcer la protection de votre serveur contre les attaques automatisées.

## 2. Authentification par clé : 

L'équipe SmartFridge doit se connecter sur le VPS avec **la clé PassPhrase**.

Windows : 

À l'aide du client putty : 

1. Génération de clefs d'authentification SSH via PuttyKeyGen : génération de clés **SSH-2-RSA de 2048 bits**, Une publique à mettre sur le serveur et une privée pour l'utilisateur.
Lors de la génération des clés nous devons mettre une **PassPhrase** pour se connecter au VPS sans mettre de mot de passe.
2. Ajout de la clé publique sur le serveur.

### Sur notre VPS : 

> Pour se connecter l'utilisateur doit mettre sa clé privée dans la configuration, ensuite il se connecte avec sa **PassPhrase**.

![PASSPHRASE VPS](https://media.discordapp.net/attachments/692057429143453706/919229266179272805/unknown.png)

## 3. Utilisation de FailBan

> * Fail2ban bloque les adresses IP appartenant à des hôtes qui tentent de casser la sécurité du système, pendant une période configurable (mise en quarantaine).
> * Il lit les logs de divers services (SSH, Apache, FTP…) à la recherche d'erreurs d'authentification répétées et ajoute une règle iptables pour bannir l'adresse IP de la source.
> * Il permet de ralentir les attaques par force brute, ainsi que les attaques par déni de service.

### Configuration de Fail2Ban 

Les fichiers de configuration de fail2ban se trouve dans **/etc/fail2ban**, 2 fichiers me seront utiles : 

> * fail2ban.conf : C’est le fichier de configuration principal avec les options par défaut pour le service fail2ban.<br>

> * jail.conf : Dans ce fichier, vous trouverez les choses que vous voulez surveiller (fail2ban appelle cela “jails »). Vous définissez ici la configuration principale pour un futur test, comme le port de service et le fichier log concerné<br>

_Configuration du fichier jail.conf_

Ce fichier est beaucoup plus intéressant, il contient tous les services à monitorer

1. Vérifiez l'adresse d'envoi des mails d'avertissement : 

> [DEFAULT]
> destemail = he201794@students.ephec.be

2. Pour activer la surveillance d'un service, il suffit de placer la variable « enabled » à « true »
Par défaut la protection du service SSH est activée, pas les autres : Si votre SSH n'écoute pas sur le port 22, pensez à le changer… (port = N° de port) 

> [sshd]
> enabled = true
> port    = ssh
> filter  = sshd
> logpath  = /var/log/auth.log
> maxretry = 6

### Sur notre VPS : 

Nous avons configuré FAIL2BAN pour la surveillance de notre service SSH : 

`EXEMPLE : Je me suis trompé de mot de passe plusieurs fois.,une mail est envoyé pour me prévenir`

![FAIL2BAN 1](https://media.discordapp.net/attachments/692057429143453706/919228326512590878/unknown.png)
![FAIL2BAN 2](https://media.discordapp.net/attachments/692057429143453706/919228442074046514/unknown.png)


## 4. UFW 

UFW est un nouvel outil de configuration simplifié en ligne de commande de Netfilter, qui donne une alternative à l'outil iptables. UFW devrait à terme permettre une configuration automatique du pare-feu lors de l'installation de programmes en ayant besoin. 

L'outil UFW n'est pas activé par défaut, il vous faut donc avoir les droits administrateur en ligne de commande. Ou de l'installer  **sudo apt-get install ufw**

1. Vérifier le statut actuel :

> sudo ufw status

2. État : actif ou inactif

Activer UFW : ( c’est-à-dire appliquer les règles définies)

> sudo ufw enable

3. Désactiver UFW : (c’est-à-dire ne plus appliquer les règles définies)

> sudo ufw disable

4. Afficher l'état actuel des règles

> sudo ufw status verbose

5. Activer la journalisation 

>  sudo ufw logging on



### Mise en place sur le VPS : Configuration du Pare-Feu

* Une autorisation pour le port SSH 
* Une autorisation pour le port SFTP
* Une autorisation pour les ports HTTP et HTTPS

## 5. rkhunter

rkhunter (pour Rootkit Hunter) est un programme qui essaye de détecter les rootkits, portes dérobées et exploits. Pour cela, il compare le hash SHA256, SHA512, SH1 et MD5 des fichiers importants avec les hash connus, qui sont accessibles à partir d'une base de données en ligne. Il alerte également l'utilisateur lorsqu'il trouve des permissions qu'il juge anormales, des fichiers cachés, des chaînes suspectes dans le kernel etc. 

Outre ce fonctionnement, RKhunter va également partir en chasse de tout comportement suspect, des comportements susceptibles d'être le fruit d'une infection, par exemple :

*     La présence de fichiers cachés inhabituels
*     La présence de signatures de rootkits et malwares connus
*     Les chaînes suspectes dans le kernel
*     Les permissions anormales (exemple : une permission 777 sur /etc/shadow)
*     Les ports en écoute
*     Détails de configuration des services sensibles (SSH par exemple)


La configuration de rkhunter se trouve dans les fichiers /etc/rkhunter.conf et /etc/default/rkhunter.
En particulier, il peut être intéressant, dans /etc/default/rkhunter, d'indiquer les options :

### Mise en place sur le serveur 

> * REPORT_EMAIL="he201794@students.ephec.be" ->  renseignez l'adresse de réception des rapports 
> * CRON_DAILY_RUN="yes" -> lancer le service


**Événement important sur le VPS** :

* les fichiers ne sont à jours
* Un membre de smartfridge à créer un utilisateur et à mis des droits d'administrateur
* L'option autoriser une connexion à root est accessible

![RKHUNTER ALERTE](https://media.discordapp.net/attachments/692057429143453706/919234568849080370/unknown.png)

**Vérification et tests des fichiers de configurations** : 

à l'aide de la commande **rkhunter -c**

![TEST RKHUNTER](https://www.it-connect.fr/wp-content-itc/uploads/2016/01/rkhunter-linux-securisation-05-730x190.jpg)


























