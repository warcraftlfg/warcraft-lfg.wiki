## Deploy 
### Development 
If you need to work on client files you will have to build all the file with the following command :  
`grunt`  
This command will watch client folder and on each change it will copy all file in www folder and complie Sass. 
### Production 
For production execute the following command :  
`grunt prod`  
This command will uglify, minified and create a version of all file before copy them in www folder.

## Launch 
### Launch all processes
For test purpose you can launch server.js and everything will be functionnal:  
`node server/server.js` (it will use config.dev.json by default).  
If you need to use multiple config file you can add try : 
`NODE_ENV=mycustomconfig server/server.js (it will user config.mycustomconfig.json file).

### Launch custom process 
The server.js command can take param to launch only one process
- -ws : WebServerProcess will start the webserver to display html page
- -cu : CharacterUpdateProcess will update character document (Bnet / Warcraftlogs / Progress...) 
- -gu : GuildUpdateProcess will update guild document (Bnet / Wowprogress ranking / progress...)
- -ru : RealmUpdateProcess will update realm document with bnet informations 
- -wp : WowProgressUpdateProcess will insert character & guild looking for guilds or members from wowprogress
- -clean : CleanerProcess will remove old ads 
- -au : AuctionUpdateProcess will check auction houses to find new people and put it to update
- -adu : AdUpdateProcess will set to update current lfg guilds & characters
- -gpu : GuildProgressUpdateProcess will compute progress and put it in guild document

## Production Architecture 
For production usage I use a lot of processes and a reverse proxy (ngnix) in front. 
<img src="http://i.imgur.com/0DB1X6q.png">

I start all of this with : 
```
# Webserver
NODE_ENV=webserver forever start -w --watchDirectory=server -a -l /dev/null server/server.js -ws
NODE_ENV=webserver2 forever start -w --watchDirectory=server -a -l /dev/null server/server.js -ws
NODE_ENV=webserver3 forever start -w --watchDirectory=server -a -l /dev/null server/server.js -ws
NODE_ENV=webserver4 forever start -w --watchDirectory=server -a -l /dev/null server/server.js -ws
NODE_ENV=webserver5 forever start -w --watchDirectory=server -a -l /dev/null server/server.js -ws
NODE_ENV=webserver6 forever start -w --watchDirectory=server -a -l /dev/null server/server.js -ws
NODE_ENV=webserver7 forever start -w --watchDirectory=server -a -l /dev/null server/server.js -ws
NODE_ENV=webserver8 forever start -w --watchDirectory=server -a -l /dev/null server/server.js -ws

# Characters Update
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu
NODE_ENV=characterupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -cu

# Guild Update
NODE_ENV=guildupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -gu

# Wowprogress Update
NODE_ENV=wowprogressupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -wp

# Auction Update
NODE_ENV=auctionupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -au

# Ad Update
NODE_ENV=adupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -adu

# Guild Progress Update
NODE_ENV=guildprogressupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -gpu

# Realm Update
NODE_ENV=realmupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -ru

# Cleaner
NODE_ENV=cleaner forever start -w --watchDirectory=server -a -l /dev/null server/server.js -clean

```
