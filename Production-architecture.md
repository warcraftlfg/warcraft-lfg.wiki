For production usage I use a lot of processes and a reverse proxy (ngnix) in front. 
<img src="http://i.imgur.com/0DB1X6q.png">

## Process Count : 
- 8 WebserverProcess (one for each CPU)
- 12 CharacterUpdateProcess (adding more may cause you to reach the BNET API request limit)
- 1 GuildUpdateProcess 
- 1 AuctionUpdateProcess
- 1 WowProgressUpdateProcess
- 1 GuildProgressUpdateProcess 

## Start script 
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

# Guild Progress Update
NODE_ENV=guildprogressupdate forever start -w --watchDirectory=server -a -l /dev/null server/server.js -gpu
```

## Crontab
And I run non persistant process (AdUpdateProcess, CleanerProcess, RealmUpdateProcess) with crontab.