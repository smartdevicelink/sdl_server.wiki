# Help
Workarounds, guides, frequently asked questions, and other helpful information is listed here.

* [Install Node.js and NPM](./installNode)
* [Frequently Asked Questions](#FAQ)

***

<a name="FAQ" />
# Frequently Asked Questions

  * [Fox is not installed error message in Linux](#fox_is_not_installed_error_message_in_Linux)


<a name="fox_is_not_installed_error_message_in_Linux" />
## Fox is not installed error message in Linux.

### Problem
In a Linux environment you installed [Fox.js](https://github.com/ssmereka/foxjs), using `npm -g install foxjs`, but are receiving a 'fox' is not installed error message when trying to run the `fox` command.  Maybe that error message looks like this:

**Command:**  

      blah@computer:~$ fox

**Response:** 

      The program 'fox' is currently not installed.  You can install it by typing:  sudo apt-get install objcryst-fox

### Solution:
You need to add the fox node module to your path.  You can do this by editing your current and future PATH variable.  For example, if the path to your npm folder is `$HOME/npm/bin` then you can add it to your path like this:

      export PATH="$PATH:$HOME/.npm/bin"

You can test to see if this command worked by typing in the `fox` command.  If this fixed your error(s), then ensure that your PATH variable always contains the path to the npm bin folder.  You can do this by adding the above command to your `.bashrc` or equivalent file.

      echo "export PATH=\"\$PATH:$HOME/.npm/bin\"" >> .bashrc

***