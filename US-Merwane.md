# US Personnelle de Merwane

## US12 : État du lieu de conservation des aliments

🕤 Story Points :

    Sprint 1 : /
    Sprint 5 : 8

### 📌 Pré-requis

* La page Lieux de stockage doit être faite pour réceptionner les données de températures et humidités.
* L'application dois être connectée au VPS. 
* Le Raspberry est installé et fonctionnel.
* Le capteur d'humidité et de température doit être connectée au Raspberry.
* Les capteurs doivent fonctionner automatiquement.
* Les données doivent être envoyées du Raspberry vers le VPS.
* Une base de données doit être préparée pour réceptionner les données.
   
        
--- 


_**US** : En tant qu'utilisateur , j'aimerais pouvoir dans mon application avoir une zone me permettant la visualisation de la température et le taux d'humidité du lieu où sont conservé mes aliments._

---

### 📋 Utilisateurs :

L'utilisateur est considéré comme toute personne qui possède un capteur de température et humidité sur son rasberry.

---

### 📋 Description Technique

Pour ce faire , il faut que mon Raspberry soit dans le même lieu (frigo, armoire) que les aliments. Le rasberry devra être équipé d'un capteur pour l'humidité et la température , dans notre cas nous utiliserons le **[DHT22 temperature-humidity sensor + extras](https://www.adafruit.com/product/385)** celui-ci nous permet de jouer les deux fonctions. Une fois que le Raspberry pie effectue la capture d'humidité et de température , les informations seront envoyer du Raspberry vers une base de données.

Enfin l'utilisateur doit voir dans l'application une zone où il verra la température et l'hygrométrie 

---

### 🔍 Critères de validation

* Le rasberry doit capter les données datées automatiquement lorsqu'il y à un grand changement de températures ou d'humidité.
* Le rasberry doit envoyer les données avec l'ID du rasberrry pour les liées à  l'utilisateur.
* L'application SmartFridge doit pouvoir récupérer les données de températures et d'humidités pour l'utilisateur qui utilise le rasberry.
* Je peux voir les données de températures et d'humidités datées dans la page Lieu de conservation de l'application SmartFridge.


### ✅ Tâches Techniques

* Connecter le capteur d'humidité et température au Raspberry.
* Configurer le Raspberry pour utiliser le capteur.
* Connecter le Raspberry au VPS.


### 👷 Maquette

![Etat du Lieu de conservation d'aliments](https://raw.githubusercontent.com/miguel-antoons/projet-integration/master/maquette/07.png)

### Taches effectuer par membres

**Lapraille Alexis :**

* Un script qui récupère les données des capteurs.

**Danlee Maxime :**

* Liaison entre la page Smartfridge état des lieux et les données du rasberry sur le vps

**Ben-Tahri Merwane :**

* Envoie des données lors de changements de températures et humidités vers le VPS.

👩🏽 Vérificateur : 

Nom : Cécile Bonnet <br>
Groupe : Cajacci Caméra IA 



    


