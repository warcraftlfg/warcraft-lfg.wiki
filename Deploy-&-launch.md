## Deploy 
#### Development
To build the client (browser) sources for development, run:

```
grunt
```

This command will watch the `client/` folder and on each change it will copy all files to the `www/` folder and compile any Sass files to CSS.

#### Production
To build the client sources for production, run:

```
grunt prod
```

This command will uglify and minify the sources in the `www/` folder for better performance.

## Launch
#### Launch all processes
For test purpose you can launch `server.js` and everything will be functional:    

```
node server/server.js -p 3000
```

This will create a `development.log` file. To use a different log file, override the `NODE_ENV` environment variable:

```
NODE_ENV=mycustomconfig server/server.js -p 3000
```

This will create `mycustomconfig.log`.

#### Launch custom process

The `server.js` command can take parameters to launch only one process:

* `-ws` - Only start the web server process to serve the client.
* `-cu` - Only start the character update process (pulls from battle.net and warcraftlogs.com, updates progress).
* `-gu` - Only start the guild update process (pulls from battle.net and wowprogress.com, updates progress).
* `-wp` - Only start the wow progress updater (pulls character and guild profile/recruitment info).

## Browse

Once the server is running, go to: `https://localhost:3000/`