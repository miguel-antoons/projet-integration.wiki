# Description textuelle

Smartfridge est un projet d'étudiants de 3e IT à l'EPHEC de Louvain-La-neuve, ce projet consiste à avoir une vision du contenu de votre frigo et de son état. Vous aurez des informations sur le aliments de votre frigo ainsi que la température, l'humidité ... . Notre projet permettra aussi d'avoir une consommation plus durable auprès de l’utilisateur.

Voici les différentes fonctionnalités dont sera composé notre projet : 

 * Scan des aliments/du contenu du frigo
 * Récupération des dates de péremption des aliments, des ingrédients, ainsi que les valeurs nutritionnelles
 * Alertes régulières sur l'état des aliments
 * Analyse de la qualité de l'air/température du frigo
 * Mesurer le temps pendant lequel la lumière est allumée (perte d'énergie lorsque le frigo est ouvert)

Le projet permettra à l’utilisateur de recevoir des informations sur les éléments de son frigo ainsi que son état, grâce à une application mobile.

L'utilisateur pourra avoir une liste d'informations concernant ses aliments comme : 

> * le fabricant de l'aliment
> * le nom de l'aliment
> * le poids de l'aliment
> * la date limite de consommation
À l'aide d'une machine que nous configurerons, l'utilisateur aura aussi la possibilité de voir l'état de son frigo tel que :

> * l'humidité contenue dans le frigo
> * la température du frigo
> * la lumière qui permettrai de mesurer la perte en énergie du frigo lorsque celui-ci est ouvert
La machine sera reliée à l'application qui permettra de recevoir les informations en temps réel.

## Fonctionnement et Installation

### Partie Physique

La pièce mère de notre projet est **un Raspberry pi** que nous utiliserons comme scanner, capteur humidité et lumière et mesure de la température.

![Frigo intélligent](https://cdn.discordapp.com/attachments/888370003504689152/891692169017057381/shema_de_frigo.png)