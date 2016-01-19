## SSL cert 
We use HTTP over SSL because Blizzard API need it (<https://dev.battle.net/docs/read/oauth>)
>When registering an application you can specify a redirect url for that key. This must be a valid HTTPS (SSL-enabled) URL.  
>After a user authorizes themselves on Battle.net's login page we will only redirect them back to this URL.

## Prepare your configuration file 
ll the configuration are in the server/app/config/