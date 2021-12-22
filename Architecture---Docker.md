# Docker

Pour la partie docker de notre VPS nous utilisons un réseau docker ainsi que 3 conteneurs docker: 
* Un réseau docker en **172.20.0.0/24**
* Un conteneur Nginx
* Un conteneur Certbot
* Un conteneur Flask
* Un conteneur MongoDb

Tout se déploie à l'aide d'un docker-compose .

---

Le réseau docker est créé directement sur le VPS et non via le docker-compose.<br>
COMMANDE POUR UTILISER DOCKER-COMPOSE (être dans le même dossier que le docker-compose) : 
* **sudo docker-compose build** -> Si vous modifiez le fichier Docker d'un service ou le contenu de son répertoire de construction, exécutez-le docker-compose buildpour le reconstruire.
* **sudo docker-compose up** -> Démarrer une stack Docker Compose
* **sudo docker-compose down** -> Détruire l'ensemble des ressources d'une stack 


## [Docker Compose](https://github.com/miguel-antoons/projet-integration/blob/develop/docker-compose.yml)

version: "3.7"


services:

> **Serveur Nginx configuration** <br>

  nginx: <br>
    build: ./nginx <br>
    container_name: nginx <br>
    restart: always <br>
    volumes: <br>
          - ./nginx/logs/nginx.log:/etc/nginx/main_access.log:rw <br>
          - ./certbot/conf:/etc/nginx/ssl:ro <br>
          - ./certbot/data:/var/www/certbot:ro <br>

    ports: <br>
      - "80:80" <br>
      - "443:443" <br>
    networks: <br>
      default: <br>
        ipv4_address: 172.20.0.5 <br>
> **Conteneur Certbot:**<br>
 certbot: <br>
    image: certbot/certbot:latest <br>
    container_name: certbot <br>
    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h & wait $${!}; done;'" <br>
    volumes: <br>
        - ./certbot/conf:/etc/letsencrypt:rw <br>
        - ./certbot/logs:/var/log/letsencrypt:rw <br>
        - ./certbot/data:/var/www/certbot:rw <br>


> **Serveur Flask configuration** <br>

  flask:<br>
    build: ./flask<br>
    container_name: flask<br>
    restart: always<br>
    environment:<br>
      - APP_NAME=MyFlaskApp<br>
      - MAIL_SERVER='XXXX'-> serveur mail du compte<br>
      - MAIL_PORT='587'-> port du serveur mail<br>
      - MAIL_USE_TLS='XXXX'-> utilisations de la couche TLS<br>
      - MAIL_USERNAME='XXXX'-> adresse email<br>
      - MAIL_PASSWORD='XXXX'-> mot de passe<br>
    
    expose:
      - 8080
    networks:
      default:
        ipv4_address: 172.20.0.6

> **Serveur MongoDB configuration** <br>

  mongodb: <br>
    build: ./mongodb<br>
    environment:<br>
      - MONGO_INITDB_DATABASE='XXXX' -> base de donénes crée en même temps que le conteneur<br>
      - MONGO_INITDB_ROOT_USERNAME='XXXX' -> nom du compte root <br>
      - MONGO_INITDB_ROOT_PASSWORD='XXXX' -> mot de passe du compte root<br>
    volumes:<br>
    - ./init-db.js:/docker-entrypoint-initdb.d/init-db.js:ro -> données injectée via un script Javascript <br>
    ports:<br>
      - 27017:27017<br>
    networks:<br>
        default:<br>
          ipv4_address: 172.20.0.7<br>

> **Ajout du réseau DOCKER** <br>
networks:<br>
  default:<br>
    external: true<br>
    name: reseau-interne-smartfridge<br>

---

## Nginx conteneur

### Dockerfile Nginx

* De l'image officielle Nginx
> FROM nginx
> *Mises à jour et Installation d'outils
> **check/install update and tools add**
> RUN apt update && apt upgrade -y 
> RUN apt install iputils-ping -y  
> RUN apt install net-tools -y
> RUN apt install nano -y
> RUN apt install sudo -y
> RUN apt install openssl -y
* Suppression du fichier default.conf
> **Remove the default nginx.conf**
> RUN rm /etc/nginx/conf.d/default.conf
* Copier un fichier configurer à l'avance dans le conteneur
> **Replace with our own nginx.conf**
> COPY nginx.conf /etc/nginx/conf.d/
> COPY headers_secure.conf /etc/nginx/snippets/headers_secure.conf

## [Fichier NGINX](https://github.com/miguel-antoons/projet-integration/tree/develop/nginx)


---

## Flask conteneur

Nous ne pouvons pas faire communiquer un  Nginx comme serveur Web HTTP et un flask en backend directement , pour cela nous devons utiliser
**uWSGI** une implémentation de serveur Web Server Gateway Interface (WSGI) qui est généralement utilisée pour exécuter des applications Web Python. .Par exemple, les données peuvent circuler comme ceci : client HTTP Nginx ↔ uWSGI ↔ application Python.

## Fichier important

* le fichier app.ini : un ini fichier pour notre uWSGI configuration.

1. [uwsgi]
2. **wsgi-file** = app.py -> Le fichier contenant l'appelable ( app)
3. **callable** = app ->  L'objet appelable lui-même
4. **socket** = :8080 -> La prise uwsgi écoutera 
5. **processes** = 4 -> 4 proccesus de travail
6. **threads** = 2 -> sur deux taches
7. **master** = true ->  le serveur wsgi sera le “master process”, tous les autres processus exécutés par la suite seront des “worker processes”
8. **chmod-socket** = 660 -> J’attribue les permissions du socket
9. **vacuum** = true -> supprimme le socket quand le serveur est éteind
10. **die-on-term** = true -> “die-on-term” pour empêcher l’uWSGI de redémarrer le programme de manière inattendue.

### Dockerfile Flask

> **Use the Python3.7.2 image**
* FROM python:3.7.2-stretch

> **check/install update and tools add**
* RUN apt update && apt upgrade -y 
* RUN apt install iputils-ping -y  
* RUN apt install net-tools -y
* RUN apt install nano -y
* RUN apt install sudo -y

> **Set the working directory to /app**
* WORKDIR /app

> **Copy the current directory contents into the container at /app** 
* ADD . /app

> **Install the dependencies**
* RUN pip install -r requirements.txt

> **EXPOSE PORT FLASK FLASK**
* EXPOSE 587/tcp

> **run the command to start uWSGI**
* CMD ["uwsgi", "app.ini"]

## [Fichier FLASK](https://github.com/miguel-antoons/projet-integration/tree/develop/flask)
---

## MongoDB conteneur

### Dockerfile MongoDB

> **Use the offical MongoDB image**
* FROM mongo:latest

> **check/install update and tools add**
* RUN apt update && apt upgrade -y 
* RUN apt install iputils-ping -y  
* RUN apt install net-tools -y
* RUN apt install nano -y
* RUN apt install sudo -y
* RUN apt install openssl -y

* COPY mongod.conf /etc

## [Fichier MongoDB](https://github.com/miguel-antoons/projet-integration/tree/develop/mongodb)
