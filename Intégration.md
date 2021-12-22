# Intégration 

**Pour ce projet, il nous est demandé d'intégrer le plus possible de la matière vue au cours de ces 3 années à l'Ephec. Ci-dessous, une liste regroupant les différents éléments d'intégration dans notre projet.**

## Électronique

* Scanneur de code barre
* Capteur de température 
* Capteur d'humidité
* Capteur de luminosité

L'aspect intégration de ce projet est l'ajout d'un scanneur externe qui permettra de scanner le code-barres du produit. Le client indiquera grâce à un bouton qui se trouve sur le boitier du scanneur, s'il veut rajouter ou supprimer le produit du frigo/placard. Le Raspberry enverra un signal à l'application (en passant par le wifi) pour lui envoyer le numéro du code-barres, ainsi que le mode demandé (Ajout ou suppression du produit).

Un capteur de température, ainsi que d'humidité sera également intégrée pour pouvoir voir à distance via à l'application, si le frigo a bien été fermé et qu'il n'y a pas de risque de péremption des aliments.

Tous ces éléments seront connectés à un Raspberry pi qui permettra de traiter les données et de les envoyées à l'application.

## Système d'Exploitation

Pour la programmation du Raspberry, il faudra interagir avec les différents éléments de Linux (file system, composant hardware, ...). Ceci permet d'intégrer des éléments et de la matière des cours de système d'exploitation 1 et 2.

## Infrastructure

Pour le projet, un serveur web central sera utilisé. Ce serveur servira de point central de l'échange des données entre l'application, le Raspberry et la base de données. C'est pour ça que le bon fonctionnement et la sécurité de ce serveur est capital. Par conséquence, pour cette partie du projet la matière des cours d'administration réseaux s'avèreront très utile.

## Base de Données

Dans le but de stocker les données de l'utilisateur et les différents aliments dans le frigo, une base de données no SQL sera utilisé. Afin d'optimiser le stockage de ces données, cette base de données dit être conçu de la façon la plus logique possible. Pour cette partie, les cours de gestion de données sera utile afin de concevoir une bonne base de données.

## Développement

En effet, pour ce projet, il faudra utiliser (diverses) langages de programmation. Parmi ces langages, on retrouvera entre autre Python et Kotlin. Les différents cours de développement (1, 2 et 3) nous aident à mieux comprendre ces langages et à écrire des programmes optimisés et propres (du point de vue du code).

## Gestion de Projet

Durant le projet, le modèle Scrum sera utilisé. Ceci est un modèle de gestion de projet appris au cours de gestion de projet. Ce cours nous aidera également dans autres domaines tels que le test driven developpment ou encore l'attribution des différents rôles au sein de l'équipe.

## Anthropologie / RSE

Dans le cadre de ce projet, nous sommes appelés à faire en sorte que notre projet soit socialement responsable. C'est-à-dire, qu'il ait une empreinte carbone minimale et dans le cas idéal qu'il remplisse un ou plusieurs objectifs de développement durable ainsi que des objectifs d'accessibilité. C'est dans cette facette dur projet que le cours d'anthropologie/RSE intervient. En effet, ce cours nous sensibilise à ces différents sujets et nous apprend comment diriger notre projet de façons à ce qu'il remplisse ces critères.

## Sécurité et réseau
[PDF sécurité](https://github.com/miguel-antoons/projet-integration/wiki/Rapport_secu.pdf)