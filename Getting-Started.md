# Installation
This version of DIH4DJS **must** be used with the following version of [discord.js v14.6.0](https://github.com/discordjs/discord.js/tree/14.6.0).

**Node.js 16.9.0 or newer is required as well as discord.js v14.6.0**
```sh-session
npm install dih4djs
yarn add dih4djs
```

# Getting Started
Creating a new DIH4DJS instance in very easy:
```javascript
const dih4djs = new DIH4DJSBuilder()
    .setClient(client)
    .setDirectory(join(__dirname, "INTERACTION_DIRECTORY"))
    .build();
```

