### Hashing du mot de passe utilisateur

Nous avons dans un premier temps opté pour la fonction de hachage **`Bcrypt`**. Nous nous sommes très vite rendu compte que celle-ci n'était pas la bonne à utiliser pour une raison de sécurité des données. Nous avons alors, dans un deuxième temps opté pour la fonction de dérivation de clé **`Argon2`**.

--- 

> BCRYPT
 
**Bcrypt** est une fonction de hachage. Son objectif principal est de convertir lentement (contrairement au SHA-256) une donnée d'entrée en une sortie de taille fixe et imprévisible (le hash).
Elle est basée sur l'algorithme de chiffrement `Blowfish`. Blowfish utilise une taille de bloc de 64 bits et la clé, de taille variable, peut aller de 32 bits à 448 bits. 

**Exemple :**  

Mot de passe : `mypassword123`  
Hash du password : `$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lh`

> Détails
- `$2a$`: Algorithme de hashing et format
- `$10$`: Coût
- `N9qo8uLOickgx2ZMRZoMye`: le salt, **22** caractères.
- `IjZAgcfl7p92ldGxad68LJZdL17lh` : les données cryptées, **31** caractères.

Le **salt** est une méthode permettant de renforcer la sécurité des informations qui sont destinées à être hachées en y ajoutant une donnée supplémentaire afin d’empêcher que deux informations identiques conduisent à la même empreinte. Le salt sera toujours différent lors d'un hashing de mot de passe ! Un mot de passe aura donc deux hash différents.

**Avantages :**
- Bcrypt protège contre les `Rainbow table attacks` (génération de plusieurs hash en fonction d'un même mot de passe) grâce aux sels.
- Bcrypt est une fonction adaptative,  c'est-à-dire qu'elle peut augmenter le nombre d'itérations afin d'être plus lente. Ainsi elle continue à être résistante aux attaques par `force brute`.
- ...

Pour plus d'informations sur Bcrypt : [https://auth0.com/blog/hashing-in-action-understanding-bcrypt/](https://auth0.com/blog/hashing-in-action-understanding-bcrypt/)

---

> ARGON 2 

Avant d'aborder les aspects plus techniques de Argon2, il faut souligner le fait que cette fonction de dérivation de clé est gagnante de la _Password Hashing Competition_ en juillet 2015. Cette compétition est un concours lancé en 2013 pour sélectionner une ou plusieurs fonctions de hachage qui puissent être recommandées pour le stockage des mots de passe. Un rapport de la compétition est disponible via le lien suivant : https://www.password-hashing.net/report-finalists.html.  

Il existe deux versions principales : **`Argon2i`** qui est la plus sûre contre les attaques par canaux secondaires et **`Argon2d`** qui est l'option la plus sûre contre les attaques de cracking GPU. 

<details>
<summary>Attaques par canaux secondaires</summary>

>`Les attaques par canaux secondaires` sont une famille d’attaques consistant à extraire une information par la récupération et l’interprétation de signaux émis « involontairement » par un système (vibrations, activité électromagnétique, consommation électrique, bruit, temps d’exécution...).
>
>Elles portent dans la majorité des cas sur l’extraction d’informations relevant de la cryptographie, comme les clés de chiffrement.  
>Plus d'informations sur les attaques par canaux secondaires : https://www.synetis.com/attaques_auxiliaires/.
</details>

**Détails :**
Les deux versions de l'algorithmes détiennent des paramètres communs :
- Un `coût temps` qui définit le temps d'exécution.
- Un `coût mémoire` qui définit l'utilisation de la mémoire.
- Un `degré de parallélisme` qui définit le nombre de threads (fils en français). 

---

**Conclusion :**  
Il est fortement recommandé de ne pas utiliser `PBKDF2` ou `Bcrypt` mais opté pour la fonction de dérivation de clé `Argon2`.
C'est pourquoi, nous avons modifié le code source de l'algorithme de hachage de Bcrypt vers Argon2.

**Sources :**  
- https://medium.com/analytics-vidhya/password-hashing-pbkdf2-scrypt-bcrypt-and-argon2-e25aaf41598e
- https://www.synetis.com/attaques_auxiliaires/
- https://www.password-hashing.net/report-finalists.html
- https://medium.com/analytics-vidhya/password-hashing-pbkdf2-scrypt-bcrypt-and-argon2-e25aaf41598e

