## Schéma général du projet SmartFridge

Voici une première version du fonctionnement de notre projet dans son ensemble: 

![Maquette du projet SmartFridge](https://media.discordapp.net/attachments/888370003504689152/889529659925090324/Screenshot_2021-09-20_at_17.10.49.png?width=599&height=676)


## Maquettes de l'application SmartFridge 

La première page correspond à la page de chargement, celle-ci est vue par l'utilisateur lorsque qu'il lance l'application. Lorsque celle-ci est lancée, il arrivera sur l'écran d'accueil (_image 2_). Voici une petite explication des 3 boutons qui se trouvent sur celle-ci :
>
>- **Connecter un SmartFridge** permet de rediriger l'utilisateur vers la page correspondant au mode d'emploi d'une connection Smartphone <-> frigo.
>- **Ajout d'un aliment** est un bouton qui va renvoyer l'utilisateur vers un formulaire d'encodage d'un aliment bien spécifique.
>- **Statistiques** est un bouton qui redirige l'utilisateur vers une page qui montre la température et l'hygrométrie d'un frigo. 

<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/01.png" width="300">
<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/07.png" width="300">
 
---


Cette page affiche tous les aliments qui ont soit été introduits manuellement ou soit tout simplement scanné.
>- Le nom du produit se trouve à gauche de chaque section (blanc ou vert)
>- La date de péremption est également présente au milieu de chaque section
>- Plusieurs gommettes de couleur (vert, orange, rouge et noir)
> - Un bouton _'point d'interrogation'_ 
>   - `Vert` : Aucune alerte, votre produit ne périme pas dans les jours qui suivent !
>   - `Orange` : Attention, votre produit arrive à sa date de péremption dans 2 jours !
>   - `Rouge` : Attention, votre produit arrive à sa date de péremption dans 1 jours !
>   - `Noir` : Votre produit est périmé !


<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/09.png" width="300">
<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/11.png" width="300">

---
<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/12.png" width="300">
<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/13.png" width="300">

---
<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/02.png" width="300">

---

La première page permet à l'utilisateur d'encoder un aliment / produit manuellement. On peut y voir plusieurs champs :
> - **Un nom** : le nom du produit  
>   - Ce champ doit contenir au maximum 30 caractères ! 
>   - Uniquement des lettres   
> - **La quantité** : en grammes  
> - **La date de péremption**  
>   - `Type date` 
> - Catégorie  
>   - Liste déroulante 

<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/10.png" width="300">
<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/14.png" width="300">

---



Cette page permet à un utilisateur de l'application de pouvoir se créer un compte, pour pouvoir s'inscrire l'utilisateur devra nous fournir 3 informations.

> - **Pseudo** : Un pseudony unique pour un utilisateur
> - **Mot de passe** : Un mot de passe fort , avec une confirmation de mot de passe.
> - **L'addresse émail** : l'adresse émail unique de 'utilisateurs

<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/03.png" width="300">


---


Cette page est la page de connexion, elle permet à l'utilisateur d'accéder ces données tel que ses aliments. Il y a des fonctionnalités supplémentaires comme un accès vers le système permettant de changer de mot de passe ou se diriger vers le système d'inscription.

> - **Adresse Email** : L'utilisateur devra y insérer son adresse email pour se connecter.
> - **Mot de passe** : L'utilisateur devra y insérer son mot de passe pour se connecter.

<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/02.png" width="300">


---


Voici les pages permettant à l'utilisateur de l'application SmartFridge de pouvoir changer son mot de passe en cas d'oubli. Ce système est composé
 de 3 étapes : 

> 1. Indication d'adresse émail : L'utilisateur devra y insérer son adresse email (existante) , pour recevoir un mot de passe par mail.
> 2. Saissisez le code : L'utilisateur devra y insérer le code par mail pour pouvoir accéder à la page de changement de mot de passe.
> 3. Mettre a jour le mot de passe : L'utilisateur devra y insérer ces nouveau mot de passe.

<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/04.png" width="300">
<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/05.png" width="300">
<img src="https://github.com/miguel-antoons/projet-integration/wiki/img/06.png" width="300">













