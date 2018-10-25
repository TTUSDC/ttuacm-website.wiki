# Things you need installed
- Install git and clone the repo + submodules

```
$ git clone --recurse https://github.com/TTUSDC/ttuacm-backend
```

- Node 8 through [nvm](https://github.com/creationix/nvm#installation). Windows users go [here](https://github.com/coreybutler/nvm-windows/releases) and install `nvm-setup.zip`
- Download and use Node 8

```
$ nvm use 8
```
- Install Yarn

```
$ npm i -g yarn
```

- Install [MongoDB](https://www.mongodb.com/download-center/v2/community)
- Set up MongoDB by creating a `data/db` in your home directory and run `mongod` to start the daemon
```
$ mkdir ~/data/db
$ mongod
```
- Create a Firebase Account and project. Call it whatever.
- Install the Firebase CLI

```
$ npm i -g firebase-tools
```

# How to Set Up Dev Environment

- Log into Firebase through the CLI

```
$ firebase login
```

- Add the project as a development environment

```
$ firebase use --add
```
- Grab Web API Key from Firebase Project

```
$ firebase function:config:set secret.password=<Web API Key>
```
- Configure your environment variables for the service you want to work on

```
$ yarn env-config
Thank You for contributing to ACM!

We will begin by setting up the environment variables
For email username and password, I recommend going to etherial.mail
Skip the clientID and secrets

What environment would you like to set up? [dev/prod] dev
What service you you like to configure?  profile
Setting up variables for profile service
init: init
firebase functions:config:set profile.init=init
Saving changes...
Would you like to save those settings for local development? [Y/n] Y
```

- **Repeat that for all services**

- For Auth, put in whatever string in the client secrets and whatever
  - db = `mongodb://localhost:27017/development`
- For Email, go to [ethereal.email](https://ethereal.email/) and make a fake email account
- For Profile input anything for init
- For Team input anything for init
- You have to do a `yarn env-config` for `connections` as well
  - protocol = `http`
  - host = `localhost:5000/<Your Project Name>/us-central1`

```
$ yarn serve
```

- Checkout and start coding!

# Windows Extra Steps
```
$ firebase functions:config:get > .runtimeconfig.json
```