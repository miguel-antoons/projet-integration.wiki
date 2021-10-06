## Schéma général du projet SmartFridge

Voici une première version du fonctionnement de notre projet dans son ensemble: 

![Maquette du projet SmartFridge](https://media.discordapp.net/attachments/888370003504689152/889529659925090324/Screenshot_2021-09-20_at_17.10.49.png?width=599&height=676)

## Maquettes de l'application SmartFridge 

La première page correspond à la page de chargement, celle-ci est vue par l'utilisateur lorsque qu'il lance l'application. Lorsque celle-ci est lancée, il arrivera sur l'écran d'accueil (_image 2_). Voici une petite explication des 3 boutons qui se trouvent sur celle-ci :
>
>- **Connecter un SmartFridge** permet de rediriger l'utilisateur vers la page correspondant au mode d'emploi d'une connection Smartphone <-> frigo.
>- **Ajout d'un aliment** est un bouton qui va renvoyer l'utilisateur vers un formulaire d'encodage d'un aliment bien spécifique.
>- **Statistiques** est un bouton qui redirige l'utilisateur vers une page qui montre la température et l'hygrométrie d'un frigo. 

![page_chargement](https://github.com/miguel-antoons/projet-integration/blob/master/maquette/page_chargement.png)
![page_accueil](https://github.com/miguel-antoons/projet-integration/blob/master/maquette/Accueil sans connection.png)

 
---

La première page correspond à la page qui répertorie les différents frigos / armoires qui ont déjà subi une connection. Certaines statistiques comme la température et l'hygrométrie y figurent également.
La deuxième page affiche tous les aliments qui ont soit été introduits manuellement ou soit tout simplement scanné.
>- Le nom du produit se trouve à gauche de chaque section (blanc ou vert)
>- La date de péremption est également présente au milieu de chaque section
>- Plusieurs gommettes de couleur (vert, orange, rouge et noir)
> - Un bouton _'point d'interrogation'_ 
>   - `Vert` : Aucune alerte, votre produit ne périme pas dans les jours qui suivent !
>   - `Orange` : Attention, votre produit arrive à sa date de péremption dans 2 jours !
>   - `Rouge` : Attention, votre produit arrive à sa date de péremption dans 1 jours !
>   - `Noir` : Votre produit est périmé !


![page_mes_SmartFridges](https://github.com/miguel-antoons/projet-integration/blob/master/maquette/page_mes_SmartFridges.png)
![page_liste_produits](https://github.com/miguel-antoons/projet-integration/blob/master/maquette/page_liste_produits.png)

---

![page_légende](https://github.com/miguel-antoons/projet-integration/blob/master/maquette/page_l%C3%A9gende.png)
![page_détails_produit_01](https://github.com/miguel-antoons/projet-integration/blob/master/maquette/page_d%C3%A9tails_produit_01.png)

---

![page_détails_produit_02](https://github.com/miguel-antoons/projet-integration/blob/master/maquette/page_d%C3%A9tails_produit_02.png)
![page_connection_SmartFridge](https://github.com/miguel-antoons/projet-integration/blob/master/maquette/page_connection_SmartFridge.png)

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

![page_ajout_produit](https://github.com/miguel-antoons/projet-integration/blob/master/maquette/page_ajout_produit.png)
![page_paramètres](https://github.com/miguel-antoons/projet-integration/blob/master/maquette/page_param%C3%A8tres.png)


