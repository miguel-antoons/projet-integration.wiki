# Technical Tasks

## TT 01: Maquette de l'app

🕤 Story Points :
===============
4.5

📌 Préconditions :
================
* Technique:
     /

🔎 Détails :
=============
Design de l'app mobile, pour la visualiser cliquer sur le lien suivant: https://www.canva.com/design/DAErZmtHdec/2bglwA_-mW2qhbrBJRA5ow/watch?utm_content=DAErZmtHdec&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

✅ Critères de validation :
===============

* La maquette et complète et bien documentée

## TT 02 : Mise en place du GitFlow

🕤 Story Points :
===============
2.1


📌 Préconditions :
================
* Technique:
     /

🔎 Détails :
=============
Installation d'un GitFlow

✅ Critères de validation :
===============

* Le GitFlow a bien été implémenté chez chacun
* Une section sur le wiki est créée

## TT 03: Préparation du Frontend

🕤 Story Points :
===============
2.6


📌 Préconditions :
================
* Technique:
     Posséder un mac pour certaines fonctionnalités

🔎 Détails :
=============
Installation du squelette de l'application au niveau Frontend.

Pour les détails de l'installation voir les étapes sur la doc suivante: https://kotlinlang.org/docs/kmm-getting-started.html

✅ Critères de validation :
===============

* Un dossier pour la version Android de l'app est présent
* Un dosser pour la version IOS est présent
* Android Studio a été installé
* Pour IOS, Xcode est installé (nécessite un mac)
* Dans Android studio, le plugin Kotlin est à jour et le plugin Kotlin multiplateform mobil est installé
* Le JDK est installé https://www.oracle.com/java/technologies/downloads/
* Le type d'application est KMM
* Le minimum SDK est Android Jelly Bean API 16

## TT 04 : Kotlin et XML

🕤 Story Points :
===============
3

📌 Préconditions :
================
* Technique:
     /

🔎 Détails :
=============
Se familiariser avec Kotlin

✅ Critères de validation :
===============

* /

## TT 05 - Préparation de le BDD

🕤 Story Points :
===============
Sprint 1 : 4.0
Sprint 2 : 3

📌 Préconditions :
================
* Technique:
     /

🔎 Détails :
=============
Installation et configuration d'une base de donnée (MongoDB)
Connection avec l'application / android studio.

✅ Critères de validation :
===============

* La base de donnée est disponnible et fonctionnelle
* La base de données a été mise en place localement
   Voir tuto : https://www.prisma.io/dataguide/mongodb/setting-up-a-local-mongodb-database

## TT 06: Préparation du Backend

🕤 Story Points :
===============

- Sprint 2 : 3

📌 Préconditions :
================
* Technique:
     /

🔎 Détails :
=============
Installation de la partie backend (python) avec le framework Flask.

✅ Critères de validation :
===============

- Methode post et get fonctionne

Taches par membre de l'US
==============

Chacun des membres de l'équipe travaill sur une API donc une préparation donc la préparation de backend est pour tous


## TT 07 : Préparation Tests unitaires et intégrations Backend

🕤 Story Points :
===============

- Sprint 2 : 3
- Sprint 3 : 3

📌 Préconditions :
================
* Technique:
     TT 07

🔎 Détails :
=============
Installation et automatisation des tests Python avec Git action.

✅ Critères de validation :
===============

- Un fichier test.py est disponnible et contient la classe des tests unitaire et d'intégrations unitest.
- Un yml est prêt sur git action afin de lancer les tests automatiquement lors des pull / merge / push

## TT 08 : Préparation Tests unitaires et intégrations Frontend

🕤 Story Points :
===============
- Sprint 2 : 3
- Sprint 3 : 5

📌 Préconditions :
================
* Technique:
     TT 03

🔎 Détails :
=============
Installation et automatisation des tests Kotlin avec Git action.

✅ Critères de validation :
===============

- Un fichier est disponnible et contient la classe des tests unitaires et d'intégrations pour kotlin.
- Un yml est prêt sur git action afin de lancer les tests automatiquement lors des pull / merge / push

## TT 9 : Mise en place du raspberry

🕤 Story Points :
===============
Sprint 2 : 3.3
Sprint 3 : 5.0

📌 Préconditions :
================
* Technique:
     /

🔎 Détails :
=============

Le rasberry est en place et prêt à accueillir les différents modules qui lui seront ajoutés. Un OS a été installé avec les permissions adéquates et la rasberry est capable de communiquer avec la base de données.

✅ Critères de validation :
===============

* Un OS linux est installé
* Le rasberry est correctement configuré au niveau des permissions utilisateurs et sécurité ( le moindre privilège )
* Le rasberry est connecté au réseau

## TT 10: Communication entre le Raspberry et le scanner

🕤 Story Points :
===============
- Sprint 3 : 5
📌 Préconditions :
================
* Technique:
     TT 10

🔎 Détails :
=============
Le raspberry parvient a communiquer avec le scanner de code barre. On entend par là que des potentielles données pourraient transiter entre le scanner et le rasberry.

✅ Critères de validation :
===============

* Le scanner s'allume
* Le scanner detecte si il s'agit d'un code bar ou qrcode

## TT 11: Préparation serveur

🕤 Story Points :
===============
- Sprint 4 : 5

🔎 Détails :
=============

OVH : 

1. Commande le VPS chez OVH


VPS : 

1. Connexion SSH
2. Installer Docker




✅ Critères de validation :
===============

* Connexion SSH
* Installer Docker
* installer le serveur web dans un container docker
* Installer la base de données dans un container docker
* Installer le backend dans un container docker


## TT 12 : Communication entre le capteur de température et le Raspberry

🕤 Story Points :
===============

Sprint 1 : 4
Sprint 4 : 5

📌 Préconditions :
================
* Technique:
     /

🔎 Détails :
=============
Installation du capteur  de température et humidité sur le raspberry.

✅ Critères de validation :
===============

* Le Raspberry reçoit bien les données du capteur de température

## TT 13 : Sécurité de tout le serveur

🕤 Story Points :
===============
- Sprint 5 : 8

🔎 Détails :
=============

###La sécurisation de notre serveur en Ligne. 

* Modifier le port d’écoute par défaut du service SSH
* Authentification par clé 
* fail2ban
* UFW
* rkhunter



###Sécurisation du serveur Nginx

* HTTPS
* cacher le numéro de version de Nginx.
* Caché le type de serveur
* Désactiver les méthodes HTTP indésirables
* Attaque de détournement de clic
*Protection X-XSS

###Sécurisation du serveur Backend Flask
* HTTPS
* TOKEN API


###La sécurisation de notre base de données

* Appliquer le contrôle d'accès et l'authentification
* Configurer le contrôle d'accès basé sur le rôle 
* Crypter la communication
* Limiter l'exposition réseau
* Vérification des comptes et bases de données par défaut

Taches par membre de l'US
==============

Maxime Danlee : 

-  TOKEN API

Ben-Tahri Merwane : 

- Tout

## TT 14 : Préparation Tests End 2 End

🕤 Story Points :
===============

Sprint 5 : 5

📌 Préconditions :
================
* Technique:
     voir les préconditions relatives aux US concernées
     
* US
     US 1 + n'importe quelle autre US afin d'avoir une interface

🔎 Détails :
=============

Des tests end 2 end ont été effectué sur l'application afin de tester l'expérience utilisateur sur différents appareils.

✅ Critères de validation :
===============

* Un rapport de test est disponible sur différents appareils avec mode portrait et paysage.

## TT: 15 : Préparation du rapport final

🕤 Story Points :
===============

Story point sprint 6 : 2


📌 Préconditions :
================
  
/

🔎 Détails :
=============

Le wiki du projet est complet pour le jour de la défense.

✅ Critères de validation :
===============

* Voir checklist

## TT 16: Rapport sécu

🕤 Story Points :
===============

Story point sprint 6 : 5


📌 Préconditions :
================
  
/

🔎 Détails :
=============

Faire le rapport en sécurisation

✅ Critères de validation :
===============

* Le rapport reprend les points du wiki

## TT 17: Vérification de la US perso

🕤 Story Points :
===============

Sprint 6 : 0.5


📌 Préconditions :
================
  
 avoir réalisé sa US perso et mit la première version du fichier excel sur le groupe teams.

🔎 Détails :
=============

L'étudiant vérificateur d'un autre groupe valide notre US perso et nous faisons de même avec lui.

✅ Critères de validation :
===============

* Le vérificateur approuve la US
* Nous avons vérifié une US d'un autre groupe



