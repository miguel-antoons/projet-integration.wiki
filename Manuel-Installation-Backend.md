## FLASK en local : 

### Mise en place du backend en local

Ceci sont les étapes à suivre afin de mettre en place le backend en local ainsi que de le mettre à jour.

1) Aller dans le dossier flask en créer un `venv` grâce à la commande : `python3 -m venv venv` (pour windows)
2) Activer votre venv grâce à la commande : `.\venv\Scripts\activate.bat`
3) Installer la librairie pymongo et flask : `pip install pymongo` , `pip install flask` ou grâce au `requirement.txt` qui contient déja toute les librairie tapper cette commande : **`pip install -r ./requirements.txt`**
4) lancer le serveur flask grâce à la commande : `flask run --no-debugger`