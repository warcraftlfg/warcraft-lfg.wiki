In order to use mongodb with a great number of documents, you need to create indexes. If you need more informations on mongodb indexes please visit the official documentation <https://docs.mongodb.org/manual/indexes/>.  

## Characters indexes 
```
db.characters.createIndex({"ad.lfg":1},{background:true,sparse:true})
db.characters.createIndex({region:1,realm:1,name:1},{background:true})
db.characters.createIndex({id:1},{background:true})
```
## Guilds indexes 
```
db.guilds.createIndex({"ad.lfg":1},{background:true,sparse:true})
db.guilds.createIndex({region:1,realm:1,name:1},{background:true})
db.guilds.createIndex({id:1},{background:true})
```
## Realms indexes 
```
db.realms.createIndex({name:1,region:1},{background:true})
```
## Current Progress indexes (Hellfire Citadel) 
```
db["Hellfire Citadel"].createIndex({region:1,realm:1,name:1,boss:1,bossWeight:1,difficulty:1,timestamp:1,source:1},{background:true})
```
## Users indexes 
```
db.users.createIndex({id:1},{background:true})
```
