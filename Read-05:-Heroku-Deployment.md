# Read 05: Heroku Deployment
* Heroku lets you deploy, run and manage applications written in Ruby, Node.js, Java, Python, Clojure, Scala, Go and PHP.
* An application is a collection of source code written in one of these languages, perhaps a framework, and some dependency description that instructs a build system as to which additional dependencies are needed in order to build and run the application.

## Getting Started

### CLI Installation
* Windows: [https://cli-assets.heroku.com/heroku-x64.exe](https://cli-assets.heroku.com/heroku-x64.exe)
* Mac: `brew install heroku/brew/heroku`
* Linux (Ubuntu): `sudo snap install heroku --classic`

### Logging In
* Use `heroku login` to log in through a browser

### node and npm
* `node --version` to check if Node.js install is over version 8. If not, `curl -sL https://deb.nodesource.com/setup_13.x | sudo -E bash -
sudo apt-get install -y nodejs`
* `sudo apt-get install npm`

## Deploying an App
* `heroku create <app name>` creates an app on Heroku and prepares it to receive your code.
* When you create a Heroku app, a new git branch called heroku is generated. You can deploy your code with `git push heroku master`

### Viewing the App
* `heroku open` opens the app at its url

### Run the app locally
* `heroku local web`

## Procfiles
* Use a Procfile, a text file in the root directory of your application, to explicitly declare what command should be executed to start your app.
* `web: node index.js` defines the command to start the app as node index.js. You can choose your appropriate file.

## Dependencies
* Use `npm init --yes` to add necessary dependencies to your package.json file