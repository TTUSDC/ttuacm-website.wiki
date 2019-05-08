# Things you need installed
- Install git and clone the repo + submodules

```
$ git clone https://github.com/TTUSDC/ttuacm-website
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

# Migrating users from Mongo Atlas to Firebase

## Prerequisites
- [ ] The mongo atlas users json file - will be referred to as `mongo_users.json`
- [ ] The script file - `convert_atlas_users_to_firebase_users.py`. It can be found inside the `scripts` folder of the main repo 
- [ ] `firebase cli` - verify by typing `firebase` in your shell to see if anything comes up. I believe you can install it globally through yarn (`yarn global add firebase-tools`).
- [ ] The following information (Ask Miggy for these values):
    - hash algorithm: `<ha>`
    - salt rounds: `<sr>`
    - secret: `<secret>`

## Procedure (All from your shell)
- Make sure you are in your local `ttuacm-website` repo
- Convert the secret to a base64 string
- (Optional - _just for testing_) Convert only 5 users for now: Add the `count = 0` before the for loop, `if count == 5:\n break` after the for loop declaration, and the `count += 1`.<br> The for loop right before the print statement telling the number of processed lines should look like this:
```Python
count = 0
for i,mongo_user in enumerate(lines_of_interest):
    if count == 5:
        break
    email = mongo_user['email']
    if re.fullmatch(r"[^@]+@[^@]+\.[^@]+", email) and email not in emails_set and bool(mongo_user["verified"]):
        if not mongo_user["password"]:
            continue

        emails_set.add(email)
        converted = convert(mongo_user)
        users_list.append(converted)
    count += 1
```
- Run `python convert_atlas_users_to_firebase_users.py -i mongo_users.json -o <output_name.json>`. \
    Make sure the output name is still in the repo. If that is confusing, run the script with `convert_atlas_users_to_firebase_users.py` with `-h` for help.
- Then, run `firebase login` to login
- run 
```bash
firebase auth:import '<output_name>' --hash-algo='<ha>' --salt-separator='<secret>' --rounds='<sr>'
``` 
_Remember, the secret here should be the base64 version of the string that Miggy gave you._
- If there is no error then everything worked fine!
- Go to `https://console.firebase.google.com/`, and under your project, then under `Authentication\Users`. __The authenticated users should be present!!__
- (Optional) If you have set the user count to only 5, make sure to remove it and then, you should be able to import all the users.