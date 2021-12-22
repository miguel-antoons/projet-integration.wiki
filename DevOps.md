# DEVOPS SMARTFRIDGE

Le DevOps est un mouvement qui vise à concilier deux corps de métier : le développeur logiciel (dev) d'une part, l’administrateur de systèmes et d'architectures (ops) d'autre part. 


## Aspect Développement : 

Le développement de l'application se déroule en équipe .

## Tests automatisés : 

Nous effectuons des tests automatiser à l'aide du Git Action , pour l'instant nous avons des tests unitaires et d'intégration qui sont testé à chaque push sur le github

## Aspect OPS : 

Le déploiement de u backend s'effectue sous conteneurs docker.

## Test et déploiement automatiser : 

[Git actions](https://github.com/miguel-antoons/projet-integration/blob/develop/.github/workflows/unittest.yml)

1. À chaque push ou pull request sur la branche develop, le git Action vérifie les tests de backend.
2. Si les tests sont acceptés le git action construit les conteneurs docker et les push sur des répertoires docker hub. 
3. Le git action envoie un signal au Webhook du VPS, ainsi le VPS lancer son script qui permet de redéployer les nouvelles images docker sur le VPS  et lancer le docker-compose.


**Script shell pour redéployer les conteneurs docker avec les nouvelles images à jours**

    #!/usr/bin/env bash

    sudo docker pull niutalol/pi_flask:latest
    sudo docker pull niutalol/pi_nginx:latest
    sudo docker pull niutalol/pi_mongodb:latest

    sudo docker-compose up -d








