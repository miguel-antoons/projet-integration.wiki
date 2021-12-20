# Database

Pour le moment nous utilisons chacun une base de données en local. Avec deux collections, une `Users` et une `Aliments`.


## Schéma de la base de données SmartFridge:
![schéma db](https://media.discordapp.net/attachments/692057429143453706/921890963083898990/unknown.png)

### "Aliments" exemple :  
```
{  
   "_id":{     
      "$oid":"616ddebf0bd63bb3367d13fa"   
   },   
   "name":"POMME",  
   "quantity":"500",  
   "date":"18/10/2021",   
   "category":"Fruits",  
   "place":"Frigo",  
   "ingrédient": [],   
   "weigth":"300",  
   "energy":"250",  
   "fat":"35",  
   "carbohydrates":"10",  
   "proteins:"29",  
   "minerals":"2"
}
```
  

### "Users" exemple :  
``` 
{
   "_id":{
      "$oid":"61646ccb5f9c22609116bef3"
   },
   "name":"Scofield",
   "firstName":"Michael",
   "email":"test@gmail.com",
   "pseudo":"Miki",
   "password":"Miki1234"
}


```
## Implémentation de la base de données en local :  
1) Télécharger Mondodb et Mongodb Compass [Download](https://www.mongodb.com/try/download/community)
2) Lancer MongoDB Compass et cliquer sur connect
3) Créer une nouvelle base de données "SmartFridge"
4) Créer deux nouvelles collections Users et Aliments


