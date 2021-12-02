# DEVOPS SMARTFRIDGE

Le DevOps est un mouvement qui vise à concilier deux corps de métier : le développeur logiciel (dev) d'une part, l’administrateur de systèmes et d'architectures (ops) d'autre part. 


## Aspect Developpement : 

Le dévloppement de l'application se déroule en équipe .

## Test automatiser : 

Nous effectuons des tests automatiser à l'aide du Git Action , pour l'instant nous avons des tests unitaires et d'intégration qui sont téster à chaque push sur le github




## Aspect OPS : 
**LOCAL **
Pour l'instant nous déployons notre application sur des conteneurs docker à l'aide d'un docker compose . Le fonctionnement du backend se retrouve sur 3 conteneurs : 

- Un conteneur Flask
- Un conteneur Docker
- Un conteneur Nginx

Tout ce déroule sur un réseau docker.



