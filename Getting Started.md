# Getting Started
A quick guide to installing, configuring, and running an instance of the SDL server.

  1. Install [Node.js](http://nodejs.org/) and [NPM](https://www.npmjs.org/), you can use this [guide](https://github.com/smartdevicelink/sdl_server/wiki/Install-Node.js).
  2. Install or setup a [MongoDB](http://docs.mongodb.org/manual/installation/) Database.
  4. Install the dependancies:  `git`, `make`, and `g++`
  
       For Ubuntu: `sudo apt-get install git make g++` 
 
  3. Install Fox.js, a framework used to run the SDL server.

        npm -g install foxjs
 
  4. Download and install a new instance of the SDL server.
    
        fox new MyServerName sdl_server -- -i

      The server is now started and you can view it by going to [localhost:3000](http://localhost:3000) in your browser.  If the fox command does not work, checkout the [help](https://github.com/smartdevicelink/sdl_server/wiki/Help#fox_is_not_installed_error_message_in_Linux) page for more info.

  5. Configure the server using the `/server/configs/config.js` file.  As you save changes to the server's files it will automatically restart applying the changes.


## Start Server
A server can be started by issuing the start command from anywhere within the project folder.

    fox start

By default the server will start in production mode.  You can specify different node environments using CLI switches.

* `-l`:  **Local** mode starts the server using nodemon at the IP address "localhost" using the local database.  Debug mode is also enabled.
* `-d`:  **Development** mode starts the server using pm2 in a production like mode using a development database.  Debug mode is also enabled.
* `-p`:  **Production** mode starts the server using pm2 in a production mode using the production database.  Debug mode is disabled.

So for example we can start the server in local mode:

    fox start -l
