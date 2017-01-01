
## User HOME Directory
On Windows OS, `$HOME` is `C:\Users\<username>`

## NPM

Node Package Manager needs a `package.json` file. Start by running npm init to create one. 

NPM has a number of directories and files for configuration 
    `C:\Users\<username>\AppData\Roaming\npm`
and
    `C:\Users\<username>\.npmrc`
Config info can be viewed via: npm help config

From the directory with the application files run
`C:/Users/<username>/AppData/Roaming/npm/http-server -p8000 -c-1`

Globally versus Locally
$ npm bin
C:\mycode\noendin\github-pages\node_modules\.bin
$ npm bin -g
C:\Users\<username>\AppData\Roaming\npm

By default, `npm install` will install all modules listed as dependencies in package.json.

You can use shortcut -S and -D there -S is --save and -D is '--save-dev. --save (or simple -S): Package will appear in your dependencies. --save-dev (or simple -D): Package will appear in your devDependencies.

## Docker

Under this directory, there is a .docker directory










