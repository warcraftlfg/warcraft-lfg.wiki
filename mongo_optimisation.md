In order to use mongodb with a great number of documents, you need to create indexes. If you need more informations on mongodb indexes please visit the official documentation <https://docs.mongodb.org/manual/indexes/>.  

## Characters indexes 
```
db.characters.createIndex({"ad.lfg":1},{background:true,sparse:true})
db.characters.createIndex({region:1},{background:true})
db.characters.createIndex({realm:1},{background:true})
db.characters.createIndex({name:1},{background:true})
db.characters.createIndex({"ad.updated":1},{background:true})
db.characters.createIndex({"bnet.items.averageItemLevelEquipped":1},{background:true})
db.characters.createIndex({"progress.Hellfire Citadel.score"":1},{background:true})
```
## Guilds indexes 
```
db.guilds.createIndex({"ad.lfg":1},{background:true,sparse:true})
db.guilds.createIndex({region:1},{background:true})
db.guilds.createIndex({realm:1},{background:true})
db.guilds.createIndex({name:1},{background:true})
db.guilds.createIndex({"ad.updated":1},{background:true})
db.guilds.createIndex({"wowProgress.world_rank":1},{background:true})
db.guilds.createIndex({"progress.Hellfire Citadel.score"":1},{background:true})
```
## Realms indexes 
```
db.realms.createIndex({name:1,region:1},{background:true})
```
## Current Progress indexes (Hellfire Citadel) 
```
db["Hellfire Citadel"].createIndex({region:1},{background:true})
db["Hellfire Citadel"].createIndex({realm:1},{background:true})
db["Hellfire Citadel"].createIndex({name:1},{background:true})
db["Hellfire Citadel"].createIndex({boss:1},{background:true})
db["Hellfire Citadel"].createIndex({difficulty:1},{background:true})
db["Hellfire Citadel"].createIndex({timestamp:1},{background:true})
db["Hellfire Citadel"].createIndex({source:1},{background:true})

```
## Users indexes 
```
db.users.createIndex({id:1},{background:true})
```
