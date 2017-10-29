# Setup with NPM

NPM allows you to easily handle code library dependencies within you project. No longer do you need to manually download a zip and copy files to the correct file location.

To begin, create a new folder somewhere from your terminal

```
cd project/         # Change to some some directory on your computer
mkdir your-chatbot  # Make the new directory
cd your-chatbot
```

Now we want to setup our project.

Assuming you have node installed on your machine (On a mac, you can use `brew install node`)

```
npm init
```

Follow the prompts to begin your project. You probably won't have to change anything (leave most things blank by just hitting `enter`). This creates a file `package.json` which simply describes the project.

## Setup your script

Create a `.js` file to store your script

```
touch index.js
echo "console.log('it works')" > index.js
```

## Run your script

```
node index.js
```

## Slack Bot API

Now, you can follow guidelines from https://github.com/mishk0/slack-bot-api to build your program. (First take a look at "Installation" in the README). After you install, take a look at the contents of `package.json`, the dependency has been added to the file.
