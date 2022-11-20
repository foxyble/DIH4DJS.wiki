# Installation
This version of DIH4DJS **must** be used with the following version of [discord.js v14.6.0](https://github.com/discordjs/discord.js/tree/14.6.0).

**Node.js 16.9.0 or newer is required as well as discord.js v14.6.0**
```sh-session
npm install dih4djs
yarn add dih4djs
pnpm add dih4djs
```

# Getting Started
Creating a new DIH4DJS instance in very easy:
```javascript
const dih4djs = new DIH4DJS(client, {
    packages: ["./systems/"],
    logging: {
        blocked: [
            DIH4DJSLogger.Type.SlashCommandRegistered
        ]
    }
});
```

## Manual Command Registration
To manually register commands, disable automatic command registration by setting the `registerOnReady` property to `false`. Then using the following methods **AFTER** you've created your DIH4DJS instance.
```javascript
const dih4djs = new DIH4DJS(client, {
    registerOnReady: false,
    logging: {
        blocked: [
            DIH4DJSLogger.Type.SlashCommandRegistered
        ]
    }
});
dih4djs.addSlashCommands(new HelloWorldCommand(), new SomethingInterestingCommand());
dih4djs.addContextCommands(new HelloWorldContext(), new SomethingInterestingContext());
```

*PS:* When manually registering commands make sure you run `DIH4DJS#registerInstactions()` **AFTER** you have added your commands.

## Automatic Command Registration
Alternatively, you can specify packages/directories on the `DIH4DJS` instance which will be scanned for all instances extending the following:
- `SlashCommand`
- `ContextCommand.User`
- `ContextCommand.Message`
```javascript
const dih4djs = new DIH4DJS(client, {
    packages: ["./systems/"],
    logging: {
        blocked: [
            DIH4DJSLogger.Type.SlashCommandRegistered
        ]
    }
});
```
Upon initialising the `DIH4DJS` instance the given directories will be scanned for commands and will be registered if automatic command registration is enabled.

