# Things you need installed
- Install git and clone the repo
- Node 8 through [nvm](https://github.com/creationix/nvm#installation)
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

- Log into Firebase through the CLI

```
$ firebase login
```

- Add the project as a development environment

```
$ firebase use --add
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

- Run that service

```
$ yarn serve:profile
```

- Checkout and start coding!