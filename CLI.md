# Command Line
//TODO: this

## Arguments
Command line arguments can be passed to into a node application when starting the server.  The arguments allow you to trigger special conditions or events.  One example is installing the server:

    node app.js -i

When using fox, arguments to be passed to the node server are placed after the `--` argument.  An example of passing the install server argument looks like this:

    fox start -l -- -i

### Argument List
The SDL node server accepts the following command line arguments:

* `-i`:  **Install** the node server by setting up anything it requires to run.  This includes initalizing database elements, creating folders, etc.
* `-u`: **Uninstall** the node server by undoing any tasks the install performed.  This includes removing items from the database, deleting folders, etc.


<a name="enviormentModes" />
## Environment Modes
//TODO: this

By default the server will start in production mode.  You can specify different node environments using CLI switches.

* `-l`:  **Local** mode starts the server using nodemon at the IP address "localhost" using the local database.  Debug mode is also enabled.
* `-d`:  **Development** mode starts the server using pm2 in a production like mode using a development database.  Debug mode is also enabled.
* `-p`:  **Production** mode starts the server using pm2 in a production mode using the production database.  Debug mode is disabled.

So for example we can start the server in local mode:

    fox start -l