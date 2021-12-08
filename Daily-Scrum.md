# Sprint 4 : Daily Scrum

## Mardi 16-11-2021, 17h à 18h30 - Scrum Master : Alexis

Tout les membres sont présent.

### Eliott :  

**avant :** terminer hashing password, pas encore tester mais normalement ok - qr code ok  
  
**après :** terminer inscription sur tout les point (sécurité,...) et lié avec l'us de connexion
  
### Mathis :  

**avant :** les données peuvent être GET, les aliments s'affichent directement dans la liste mais problèmes de compatibilité à résoudre

**après :** gérer les update de bdd
  
### Alexis :  

**avant :** le front end reset password et modifier les ids - wiki

**après :** aider pour la fin de l'us reset password si besoin, wiki rgpd et us perso
  
### Merwane :  

**avant :** terminer test api en python, ajouter les maquettes de connexion et les détaillés + trello (étape de la TT10)

**après :** terminer l'us reset password

### Miguel : 

**avant :** test kotlin (presque tout fonctionne)  
  
**après :** continuer test kotlin

### Maxime :  

**avant :** lié les differentes pages a la page de connexion et les faire pop au lancement de l'appli

**après :** fonction qui vérifie si le login existe déjà et récupérer le mot de passe hashé  
  
## Jeudi 18 Novembre, 10h

**Scrum master :** Miguel  
**Absent(s) :** Personne

### Alexis

**Avant**  
À terminé, ensemble avec les autres personnes responsables de cette user story, la US07 qui consistait à donner la possibilité à l'utilisateur de pouvoir réinitialiser son mot de pass en cas d'oubli (--> <https://trello.com/c/yB2RvxWa/45-us-07-reset-password>)  
  
**Après**  
Suite à ce daily scrum, Alexis compte se focaliser sur la partie RGPD du wiki. Plus précisément, il va s'informer sur ce qu'il faut documenter et implémenter dans notre application pour que notre projet soit conforme au RGPD.  
  
**Problèmes**  
/  

### Maxime

**Avant**  
Est occupé à la US 5.1 : inscription d'un utilisateur. Plus précisément, il tente de vérifier si un nom d'utilisateur a déjà été pris. (--> <https://trello.com/c/HF65oQlR/46-us-51-inscription-du-compte>)  
  
**Après**  
Va continuer sur sa US et va essayer de terminer la tâche sur laquelle il est occupé".  
  
**Problèmes**  
/  

### Mathis

**Avant**  
Est occupé sur la US 4 : sauvegarde de mes listes. Arrive à la fin de cette US. (--> <https://trello.com/c/Tetdo7BF/10-us-04-sauvegarde-de-mes-listes>)  
  
**Après**  
Va tenter de résoudre les problèmes et de terminer la US 4.  
  
**Problèmes**  
Rencontre des problèmes lorsque le programme ajoute des produits, la liste de produits ne se met pas à jour. Le pop-up d'un produit fait bugger l'application et la modification du produit ne fonctionne pas.

### Merwane

**Avant**  
S'est occupé de la fonction reset password. La US (US 7) est bientôt terminé il manque plus que la vérification du nouveau mot de passe.  
  
**Après**  
Après ce daily scrum, compte terminer la US 7 complètement et compte égalemnt compléter le wiki au niveau de la partie sécurité.  
  
**Problèmes**  
/  

### Eliott

**Avant**  
A fait une première version dui hashing de mot de passe (US 5.1 : inscription). A également déjà commencé la génération d'un qr-code pour la connection d'un Raspberry à un compte utilisateur.  
  
**Après**  
Va travailler sur la session d'un utilisateur pour Flask. À partir de cette session, il va continuer sur la génération d'un qr-code pour la connection d'un raspberry.  
  
**Problèmes**  
/  

### Miguel

**Avant**  
A terminé les tests pour les fichiers FragmentProduct.kt, ProductRepository.kt. A commencé les tests pour quelques autres parties du programme côté front-end (kotlin).  
  
**Après**  
Compte terminer les tests pour le fichier MainActivity.kt et les tests pour la US 2.  
  
**Problèmes**  
/  

## Mercredi 24 Novembre, 20h

**Scrum master :** Miguel  
**Absent(s) :** Personne
  
### Maxime

**Avant**  
A appliqué une amélioration au hash des mots de passe. A terminé la vérification d'un nom d'utilisateur et d'un e-mail déjà existants lors de l'inscription d'un nouvel utilisateur.  
  
**Après**  
Compte faire la partie du programme qui vérifie si l'e-mail d'un nouvel utilisateur est bien correct et existe.  
  
**Problèmes**  
/  

### Merwane

**Avant**  
A terminé les tests d'api pour la US réinitialisation de mot de passe. Par conséquence cette US est maintenant terminé. A également ajouté un schéma réseau sur le wiki et a commencé la partie du wiki qui décrit la sécurisation.  
  
**Après**  
Compte corriger une erreur qui causait la transaction du mot de passe hashé dans le lien de l'api lors de l'inscription. Compte également tester des api qui n'ont pas encore été testés.  
  
**Problèmes**  
/  

### Eliott

**Avant**  
S'est occupé également sur le hashing de mots de passe. A amélioré la page d'inscription en ajoutant une case permettant d'afficher ou non le mot de passe que l'utilisateur a entré. A contribué à la génération du qr-code pour lier un raspberry a un utilisateur. A commencé l'inmpplémentation du GDPR dans l'application, plus précisément, à ajouté une case à cocher pour accepter les termes et conditions et a commencé l'implémentaiton d'un pop-up contenant la documentation du GDPR pour notre application. Enfin, il a fait les tests d'api concernants l'inscription.  
  
**Après**  
Compte terminer la partie GDPR pour l'inscription. Compte également contribuer à la fonction permettant de vérifier si le mail d'un utilisateur est bien correct.  
  
**Problèmes**  
/  

### Mathis

**Avant**  
Est à la fin de sa US (US 4), ce qui veut dire qu'il a résolu l'affichage d'un pop-up, la modification et la supression d'un produit.  
  
**Après**  
Compte lier les produit à un utilisateur dans la base de données.  
  
**Problèmes**  
A rencontré un problème causant l'affichage de la liste de produits à l'écran à être inconsistant.  

### Alexis

**Avant**  
Est occupé sur l'implémentation du GDPR. Plus précisément : compléter le wiki, renseignements sur le sujet, supression d'un compte utilisateur, impression des données personelles.  
  
**Après**  
Compte continuer sur l'implémentation du GDPR.  
  
**Problèmes**  
/  

### Miguel

**Avant**  
A terminé les tests Kotlin le concernatn ses US.  
  
**Après**  
Compte s'occuper de la US 9 : ajout automatique des aliments et la connection d'un raspberry à un compte.
