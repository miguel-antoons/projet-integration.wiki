### Hashing du mot de passe utilisateur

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
- Bcrypt est une fonction adaptative,  c'est-à-dire qu'elle peut augmenter le nombre d'itérations afin de d'être plus lente. Ainsi elle continue à être résistante aux attaques par `force brute`.
- ...

Pour plus d'informations sur Bcrypt : [https://auth0.com/blog/hashing-in-action-understanding-bcrypt/](https://auth0.com/blog/hashing-in-action-understanding-bcrypt/)