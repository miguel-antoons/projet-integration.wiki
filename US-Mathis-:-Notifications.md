🕤 Story Points :
===============
- Sprint 1 : 3.5

📌 Préconditions :
================
* Technique :
     + Le "squelette" de l'application doit être créé

* US :
     + US 01 : Menu d'accueil
     + US 02: Ajout d'aliments

🔎 Détails :
=============
En tant qu'utilisateur, je veux pouvoir recevoir des notifications lorsqu'un produit approche à la date limite de consommation (par défaut 3 jours) et le jour même.

Lorsqu'un produit est ajouté (que ce soit manuellement ou automatiquement), sa date de péremption est enregistrée. Je veux pouvoir recevoir une notification sur l'écran de verrouillage de mon téléphone (si jamais celui-ci est verrouillé) ou directement sur mon écran si je suis occupé dessus dans le cas où un de mes produits arriverait bientôt à sa date de péremption (3 jours par défaut). Dans ce cas-ci, je veux avoir un message indiquant "Le produit X approche de sa date de péremption, pensez à le manger !". Dans le cas où un produit périmerait le jour même, je veux recevoir une notification avec le message "Le produit X doit être mangé aujourd'hui !". Les notifications sont envoyées à 12:00.

Il faut également que l'utilisateur puisse désactiver les notifications pour les produits désirés. Dans l'application, dans les listes, les produits avec une date approchant les 3 jours doivent se retrouver avec un point d'exclamation rouge à côté de la ligne. Pour les produits périmés le jour même, il faut 3 points d'exclamation.


✅ Critères de validation :
===============

* Je peux recevoir une notification sur mon téléphone (écran verrouillé et écran d'accueil) lorsque j'ai un produit dans ma liste qui approche de sa date de péremption (3 jours) respectant le format suivant : "Le produit X approche de sa date de péremption, pensez à le manger !"
* Je peux recevoir une notification sur mon téléphone (écran verrouillé et écran d'accueil) lorsque j'ai un produit dans ma liste qui périme le jour même respectant le format suivant : "Le produit X doit être mangé aujourd'hui !".
* Je peux désactiver les notifs pour un produit et les réactiver si nécessaire.
* Dans ma liste de produits, je peux voir les produits presque périmés (3 jours) à l'aide d'une bulle de couleur à droite de sa ligne. La boule a une couleur différente en fonction de l'état du produit.
* Je reçois mes notifs chaque jour à midi sauf si il est 12:00 passé et que je rajoute un produit qui périme le jour même, dans ce cas-ci, je recois la notif dès que je scan l'article / ajoute l'article.

🪖 Maquette
==============
![liste](https://trello.com/1/cards/614dc897ff7463339709a105/attachments/615e012ce9110c0c2407db51/download/liste_produits.png)
![legende](https://trello.com/1/cards/614dc897ff7463339709a105/attachments/615e014ccf2f260aa6805a09/download/legende_produits.png)