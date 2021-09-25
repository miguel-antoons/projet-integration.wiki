# Intégration 

* Scanneur de code barre
* capteur de température 
* capteur de d'humidité

L'aspect intégration de ce projet est l'ajout d'un scanneur externe qui permettra de scanner le code barre du produit. Le client indiquera grâce à un bouton qui se trouve sur le boitier du scanneur, si il veut rajouter ou supprimer le produit du frigo/placard. Le raspberry enverra un signal à l'application (en passant par le wifi) pour lui envoyé le numéro du code barre, ainsi que le mode demandé (Ajout ou suppression du produit).

Un capteur de température, ainsi que d'humidité sera également intégré pour pouvoir voir à distance via à l'application, si le frigo a bien été fermé et qu'il n'y a pas de risque de péremption des aliments.

Tous ces éléments seront connectés à un Raspberry pi qui permettra de traiter les données et de les envoyées à l'application.
