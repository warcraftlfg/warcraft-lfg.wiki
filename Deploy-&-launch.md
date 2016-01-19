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
`node server/server.js`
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

                    <--> WebServerProcess  
Internet <--> Ngnix <--> WebServerProcess  
                    <--> WebServerProcess  
                    <--> ...

