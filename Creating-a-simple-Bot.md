# Setting up a bot
First, go to [discord.com/developers/applications/](https://discord.com/developers/applications)
and click 'New Application'
![](https://media.discordapp.net/attachments/798548013319717068/798722971992064040/unknown.png?width=1582&height=1047)

Then, name your bot.

# Coding

1st Create a project & install FuwaJS with it
```zsh
mkdir my-bot
cd my-bot
npm init -y
npm install FuwaJS/Fuwa.Js
```

Now open the 'my-bot' directory in your Editor of choice

Create a new file called 'index.js'. This will be the starting point
of your bot.
```js
const fuwa = require('fuwa.js')
```