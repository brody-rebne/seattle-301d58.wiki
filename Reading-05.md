# Heroku Deployment

## Setup

Sign up for Heroku and make sure Node.js, npm, and git are installed. Install Heroku's commandline interface (CLI) and log in to your account locally, via the terminal. Set up a GitHub repo to be deployed via Heroku. The app can be deployed to Heroku through the terminal as well, or from Heroku's web UI.

## Creation

To create and deploy a simple application via the terminal, use the following commands from within your repo directory:

`heroku create` - creates the application

`git push heroku master` - pushes your code to the application codebase

`heroku ps:scale web=1` - start up an instance of the app

`heroku apps:rename my-app` - name your application (name is variable)

`heroku open` - opens your app in your browser