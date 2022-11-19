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
    .setCommandPackages("CommandDir1", "CommandDir2")
    .setTestingGuild("TestGuildId")
    .build()
```

## Manual Command Registration
To manually register commands, use the following methods **AFTER** you've `.build();` your DIH4DJS instance.
```javascript
const dih4djs = new DIH4DJSBuilder()
    .setClient(client)
    .setTestingGuild("TestGuildId")
    .build()
dih4djs.addSlashCommands(new HelloWorldCommand(), new SomethingInterestingCommand());
dih4djs.addContextCommands(new HelloWorldContext(), new SomethingInterestingContext());
```

## Automatic Command Registration
Alternatively, you can specify packages/directories on the `DIH4DJSBuilder` instance which will be scanned for all instances extending the following:
- `SlashCommand`
- `ContextCommand.User`
- `ContextCommand.Message`
```javascript
const dih4djs = new DIH4DJSBuilder()
    .setClient(client)
    .setCommandPackages("./path/to/my/commands/")
    .setTestingGuild("TestGuildId")
    .build()
```
Upon calling `.build()`, the package will register all commands that are in the specified directories.

