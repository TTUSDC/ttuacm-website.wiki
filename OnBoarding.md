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

- Connect to a mongodb instance. Take a look at mLab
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

- Fix up environment variables by running `scripts/env.py`
```
$ python{3} scripts/env.py
```

```
$ yarn serve:{client|api}
```

- Checkout and start coding!

# Windows Extra Steps
```
$ firebase functions:config:get > .runtimeconfig.json
```

# Secret Files: You need these if you are planning on running the API
- [`service_account.json`](https://console.cloud.google.com/projectselector2/iam-admin/serviceaccounts) - You need this so that you can access Google APIs from your dev machine
- `src/client/firebase_config.json` - This can be found in the Settings section of your firebase console
- `src/api/oauth/credentials.json` - Ask Miggy for this (Google Drive)
- `src/api/oauth/token.json` - Ask Miggy for this (Google Drive)