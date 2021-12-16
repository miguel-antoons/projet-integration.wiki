# US Personnelle de Merwane

## US08 : État du lieu de conservation des aliments

_**US** : En tant qu'utilisateur , j'aimerais pouvoir dans mon application avoir une zone me permettant la visualisation de la température et le taux d'humidité du lieu où sont conservé mes aliments._

### 📋 Description Technique

Pour ce faire , il faut que mon Raspberry soit dans le même lieu (frigo, armoire) que les aliments. Le rasberry devra être équipé d'un capteur pour l'humidité et la température , dans notre cas nous utiliserons le **[DHT22 temperature-humidity sensor + extras](https://www.adafruit.com/product/385)** celui-ci nous permet de jouer les deux fonctions. Une fois que le Raspberry pie effectue la capture d'humidité et de température , les informations seront envoyer du Raspberry vers une base de données.

Enfin l'utilisateur doit voir dans l'application une zone où il verra la température et l'hygrométrie 

### 📌 Pré-requis

* Le Raspberry est installé et fonctionnel.
* le capteur d'humidité et de température doit être connectée au Raspberry et faire son travail.
* les données doivent être envoyées du Raspberry vers le VPS.
* Une base de données doit être préparée pour réceptionner les données.
* La page Lieux de stockage doit être faite pour réceptionner les données de températures et humiditées
* L'application dois être connectée au VPS. 

### 🔍 Critères de validation

* Je peux capter la température et humidité à l'aide du Raspberry et ceux-ci apparaissent sur l'application.

### ✅ Tâches Techniques

* Connecter le capteur d'humidité et température au Raspberry.
* Configurer le Raspberry pour utiliser le capteur.
* Connecter le Raspberry au VPS.

### 👷 Maquette

![Etat du Lieu de conservation d'aliments](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/07.png)

👩🏽 Vérificateur : 

Nom : Cécile Bonnet <br>
Groupe : Cajacci Caméra IA 



    


