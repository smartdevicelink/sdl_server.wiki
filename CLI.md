# Command Line
The SDL server should be started via command line.  If you wish to start the SDL server when a computer is booted, we recommend using a cron job rather than an init script.  Below describes different ways to start the server.

<a name="cliIndex" />

* [Start Server](#startServer)
* [Arguments](#arguments)
    * [Argument List](#argumentList)
* [Environment Modes](#environmentModes)
    * [Local Mode](#environmentLocal)
    * [Development Mode](#environmentDevelopment)
    * [Production Mode](#environmentProduction)


<a name="startServer" />
## Start Server
The SDL node server can be started just as any other node.js server:

    node app.js

However, we recommend using [Fox.js](https://github.com/ssmereka/foxjs) because it makes management of the server easy.  So instead use:

    fox start


<a name="arguments" />
## Arguments
Command line arguments can be passed to into a node application when starting the server.  The arguments allow you to trigger special conditions or events.  One example is installing the server:

    node app.js -i

When using [Fox.js](https://github.com/ssmereka/foxjs), place arguments you want to be passed to the node server after the `--` argument. For example this is how you would pass the install server argument:

    fox start -- -i

<a name="argumentList" />
### Argument List
The SDL node server accepts the following command line arguments:

* `-i`:  **Install** the node server by setting up anything it requires to run.  This includes initalizing database elements, creating folders, etc.
* `-u`: **Uninstall** the node server by undoing any tasks the install performed.  This includes removing items from the database, deleting folders, etc.


<a name="environmentModes" />
## Environment Modes
The SDL server can be run in several different environment modes.  Each mode enables or disables specific features.  Here is a description of each environment mode supported by the SDL server:

<a name="environmentLocal" />
### Local Mode
Local environment mode is setup for developing on your local machine.  This means the server's IP address is [localhost:3000](http://localhost:3000) and uses a local instance of MongoDB.  The server also has debug mode enabled, which should display additional logs in the console and in the API calls.

You can enable local mode by setting the `NODE_ENV` variable to `local`, for example:

    NODE_ENV="local" node app.js

If you are using [Fox.js](https://github.com/ssmereka/foxjs), then you can use the `-l` argument.

    fox start -l

When using fox in local mode the server will be started with an application called nodemon.  This application will automatically restart your server whenever a file is changed, a huge time saver.

<a name="environmentDevelopment" />
### Development Mode
Development environment mode is setup for developing on an external machine.  This means the server's IP and database information should be set using the SDL server's config object.  The server also has debug mode enabled, which should display additional logs in the console and in the API calls.

You can enable development mode by setting the `NODE_ENV` variable to `development`, for example:

    NODE_ENV="development" node app.js

If you are using [Fox.js](https://github.com/ssmereka/foxjs), then you can use the `-d` argument.

    fox start -d

When using fox in development mode the server will be started with an application called pm2.  This application will automatically restart your server whenever a file is changed or crashes.

<a name="environmentProduction" />
### Production Mode
Production environment mode is setup for running your server in production.  This means the server's IP and database information should be set using the SDL server's config object.  The server also has debug mode disabled.

You can enable production mode by setting the `NODE_ENV` variable to `production`, for example:

    NODE_ENV="production" node app.js

If you are using [Fox.js](https://github.com/ssmereka/foxjs), then you can use the `-p` argument.

    fox start -p

When using fox in production mode the server will be started with an application called pm2.  This application will automatically restart your server whenever a file is changed or crashes.  It also supports soft reboots for deploying updates to the server without causing user errors.