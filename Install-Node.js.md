# How to Install Node.js
A few guides that explain how to install Node.js.  Remember there is always more than one way, so please help us document better ways.

  * [Ubuntu](#ubuntu)
  * [Mac OS X](#macosx)

<a name="ubuntu" />
## Ubuntu
  
  1. Install node dependency libraries. 
    
        sudo apt-get install python-software-properties python g++ make

  2. Add the node repository to the apt-get package manager. 

        sudo add-apt-repository ppa:chris-lea/node.js
 
  3. Update the apt-get package manager. 

        sudo apt-get update

  4. Install the newest stable version of node.js and npm. 
    
        sudo apt-get install nodejs
   
  5. Verify node.js and npm are installed by checking their versions.

        echo "Node Version: " `node -v` && echo "NPM Version:  " `npm -v`

  6. Configure npm to install global modules locally to avoid permission issues.

        echo prefix = ~/.npm >> ~/.npmrc

  7. Global modules sometimes contain executables.  You can make these available by adding npm's `bin` folder to your path.

        export PATH="$PATH:$HOME/.npm/bin" && echo "export PATH=\"\$PATH:$HOME/.npm/bin\"" >> .bashrc

<a name="macosx" />
## Mac OS X

  // TODO: create a guide using homebrew.