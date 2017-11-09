## Introduction

These are slightly more in depth installation instructions.  Before beginning the installation instructions, I would assume you have set up the following:

* Exchange Online (Office 365)
* Conference room mailboxes organized in room lists
* Exchange Web Services (EWS) enabled
* A service account with access to all conference room mailboxes and EWS
* A server to be used as a web server to host the application

***

## General Installation
1) Install [Node.js](https://nodejs.org/en/) on your server.  This will give you the two terminal commands `node` and `npm`
2) *Optional*: If you are working on a Windows Server without IIS, I like to install (cmder)[http://cmder.net/] as a console emulator.
3) To ensure Node has installed correctly, you can type `node -v` and `npm -v` in your desired console (cmd, terminal, cmder, etc.).  It should return a version number to the console.
4) Clone the repository or download the Zip file and unpackage it where you want the files to be served from.
5) Navigate to the root directory of the repository, where the `server.js` and `package.json` file is located.
6) The `package.json` file manages all of the dependencies for the application.
7) In your console at the root directory, type `npm install`.  This command will tell Node Package Manager (npm) to install all of your dependencies.


## IIS
Coming soon