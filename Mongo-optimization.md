In order to use mongodb with a great number of documents, you need to create indexes. If you need more informations on mongodb indexes please visit the official documentation <https://docs.mongodb.org/manual/indexes/>.  

## Characters indexes 
```
db["characters"].createIndex({"region": 1, "realm": 1, "name": 1}, {"background": true})
db["characters"].createIndex({"region": 1, "realm": 1, "name": 1, "id": 1}, {"background": true})
db["characters"].createIndex({"ad.lfg": 1, "ad.updated": 1}, {"background": true})
```
## Guilds indexes 
```
db["guilds"].createIndex({"region": 1, "realm": 1, "name": 1}, {"background": true})
db["guilds"].createIndex({"region": 1, "realm": 1, "name": 1, "id": 1}, {"background": true})
db["guilds"].ensureIndex({"ad.lfg": 1, "ad.updated": 1}, {"background": true})
```
## Realms indexes 
```
db["realms"].createIndex({"region": 1, "name": 1}, {"background": true})
```
## Current Progress indexes (Hellfire Citadel) 
```
```
## Users indexes 
```
db["users"].createIndex({"id": 1}, {"background": true})
```
