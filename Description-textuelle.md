# Description textuelle

Smartfridge est un projet d'étudiants de 3e IT à l'EPHEC de Louvain-La-neuve, ce projet consiste à avoir une vision du contenu de votre frigo et son état. Vous aurez les informations des aliments de votre frigo ainsi que la température, l'humidité ... . Notre projet permettra aussi d'avoir une consommation plus durable auprès de l’utilisateur.

Voici les différentes fonctionnalités dont sera composé notre projet : 

 * Scan des aliments/du contenu du frigo
 * Récupération des dates de péremption des aliments, des ingrédients, ainsi que les valeurs nutritionnelles
 * Alertes régulières sur l'état des aliments
 * Analyse de la qualité de l'air/température du frigo
 * Mesurer le temps pendant lequel la lumière est allumée (du coup temps d'utilisation du frigo)

Le projet permettra à l’utilisateur de recevoir les informations des éléments de son frigo et l'état de son frigo lui-même partout où il va avec notre application. 

L'utilisateur pourra avoir une liste d'information concernant ses aliments comme : 

> * le fabricant de l'aliment
> * le nom de l'aliment
> * le poids de l'aliment
> *  la date limite de consommation

À l'aide d'une machine que nous configurerons l'utilisateur aura aussi la possibilité de voir l'état de son frigo tel que :

> * l'humidité contenue dans le frigo
> * la température du frigo
> * La lumière qui permetterait de mesurer son temps de fonctionnement pour savoir du coup temps d'utilisation du frigo

La machine sera reliée à l'application qui permettra de recevoir les informations en temps réel.

## Fonctionnement et Installation

### Partie Physique

La pièce mère de notre projet est **un Raspberry pie **que nous utiliserons comme scanner, capteur humidité et lumière et mesure de températures.

![Frigo intélligent](https://cdn.discordapp.com/attachments/888370003504689152/891692169017057381/shema_de_frigo.png)


Dans le frigo vous retrouverez le rasberry pie avec ses composants : 

> * Un scanner : Tous les produits seront scanner pour y récupérer les données
> * Un capteur de température et humidité : Nous permet de surveiller l'état du Frigo
> * Capteur de lumière : Mesure le temps utilisations du frigo


Toutes les données récupérées par le rasberry pie seront envoyées sur notre serveur web et stocké dans une base de données.

### Partie Logiciel

L'utilisateur pourra surveiller toutes les informations envoyées par le rasberry sur son téléphone à l'aide d'une application que nous aurons développée. 

Notre utilisateur pourra retrouver : 

**Aliments : **

* une liste d'information concernant ses aliments

**Température et humidité**

* une zone avec les informations sur la température
* une zone avec les informations sur l’humidité

**Lumière : **

* les informations sur l'utilisation du frigo


## Logo

Nous avons opté pour une représentation d'un frigo connecté (intelligent) qui représente notre projet, le fait de pouvoir accéder n'importe ou aux éléments de notre frigo est représenté via une image de WiFi centrale.

![SmartFridge Logo](https://cdn.discordapp.com/attachments/888370003504689152/891639599049351168/logo.png)






