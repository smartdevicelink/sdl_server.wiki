# Command Line Switches
The SDL node server accepts a few arguments via command line.  They are:

* `-i`:  **Install** the node server by setting up anything it requires to run.  This includes initalizing database elements, creating folders, etc.
* `-u`: **Uninstall** the node server by undoing any tasks the install performed.  This includes removing items from the database, deleting folders, etc.

You can pass the command line switches to the node server by placing them after the `--` argument in fox.  For example, to install the node server you would use the following command:

    fox start -l -- -i
