# IDE
You will most likely want an IDE. An IDE stands for Integrated Development Environment. Basically its
a fancy text editor but with syntax highlighting and other features.
Some IDEs are:
- [Visual Studio Code](https://code.visualstudio.com) *recommended*
- [Atom](https://atom.io)
- ...

# Node
First, you need NodeJS. If you have already installed NodeJS skip this step. 
You can install it via a package manager like Chocolatey, Winget, or Homebrew. Or install it from the
[download page](https://nodejs.org/en/download/).

## Homebrew
```zsh
% brew install node
```

## Chocolatey
```ps
> choco install nodejs
```

## Winget
```ps
> winget install nodejs
```

# Fuwa
Now that you have node (and its subsequent package manager npm) you can create a new project
using Fuwa.js

```zsh
% mkdir my-discord-bot
% cd my-discord-bot
% npm init -y
```

Now you can open this in your Editor of choice and voila you should see something like this:
