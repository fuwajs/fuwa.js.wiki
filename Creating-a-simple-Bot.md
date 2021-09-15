# Setting up a bot
First, go to [discord.com/developers/applications/](https://discord.com/developers/applications)
and click 'New Application'
![](https://media.discordapp.net/attachments/798548013319717068/798722971992064040/unknown.png?width=1582&height=1047)

Then, name your bot whatever you like:
![](https://cdn.discordapp.com/attachments/798548013319717068/887808343568175114/create-an-application.png)

# Coding

First, create a project & install Fuwa.js with it
```zsh
mkdir my-bot
cd my-bot
npm init -y
npm install fuwa.js
```

Now open the 'my-bot' directory in your editor of choice

Create a new file called 'index.js'. This will be the starting point
of your bot.
```js
const fuwa = require('fuwa.js')
```