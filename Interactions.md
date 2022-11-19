# Slash Commands
DIH4DJS makes it quite easy to create Slash Commands.
Just let your class extends the `SlashCommand` class, and you're basically ready to go. Everything about the command itself, like the `CommandData`, must be set in the constructor.
```javascript
class TestCommand extends SlashCommand {
    constructor() {
        super(Commands.slash("test", "OMG! Test command."));
        this.setRegistrationType(RegistrationType.Guild);
    }

    /**
     * @param {Client} client The discord.js client
     * @param {ChatInputCommandInteraction} interaction 
     */
    execute(client, interaction) {
        interaction.reply({ content: "Test Command", ephemeral: true });
    }
}

module.exports = TestCommand;
```
## Subcommands
Adding a subcommand is basically the same procedure. Let's say, we want two seperate commands: `/fruit apple` & `/fruits banana`.

We can achieve this by defining the main command, `fruits`, and then adding the Subcommands.
```javascript
class FruitsCommand extends SlashCommand {
    constructor() {
        super(Commands.slash("fruits", "yummy"));
        this.addSubCommands(new AppleSubcommand(), new BananaSubCommand());
    }
}

module.exports = FruitsCommand;
```
Our Apple Subcommand class should then look like the following:
```javascript
class AppleSubcommand extends SlashCommand.Subcommand {
    constructor() {
        super(Commands.slashSub("apple", "even more yummy"));
    }

    execute(client, interaction) {
        // Logic here
    }
}

module.exports = AppleSubcommand;
```
Subcommands work just like regular Slash Commands.

The only difference is that a Subcommand must extend `SlashCommand.Subcommand` instead of `SlashCommand`.

## Subcommand Groups
Subcomand Groups are another posibility for nesting commands. With Subcommand Groups, we coule create a command structure like this:
```
fruits
├── red
│   ├── apple
│   └── cherry
└── yellow
    ├── banana
    └── pineapple
```
Where `fruits` would be the main Slash Command, the different colours, `red` & `yellow` the Subcommand Groups and the actual fruits, `apple`, `cherry`,
`banana` & `pineapple` the Subcommands.

Thus, our class should look like this:

`/fruits`
```javascript
class FruitsCommand extends SlashCommand {
    constructor() {
        super(Commands.slash("fruits", "yummy"));
        this.addSubCommandGroups(
            SlashCommand.SubcommandGroup.of(Commands.slashGroup("red", "The fruits colour"), new AppleSubcommand(), new CherrySubcommand()),
            SlashCommand.SubcommandGroup.of(Commands.slashGroup("yellow", "The fruits colour"), new BananaSubcommand(), new LemonSubcommand())
        );
    }
}

module.exports = FruitsCommand;
```
`/fruits red apple`
```javascript
class AppleSubcommand extends SlashCommand.Subcommand {
    constructor() {
        super(Commands.slashSub("apple", "even more yummy"));
    }

    execute(client, interaction) {
        interaction.reply({ content: "Apples are red" });
    }
}

module.exports = AppleSubcommand;
```

# Context Commands
The process of creating Context Menu Commands is very similar to Slash Commands. First, you have to define what type of Context Command it is, by either extending `ContextCommand.User` or `ContextCommnad.Message`.

## User Context Menus
```javascript
class PingContextMenu extends ContextCommand.User {
    constructor() {
        super(Commands.user("ping"));
    }

    async execute(client, interaction) {
        interaction.reply({ content: 'Pong!' });
        // Logic here
    }
}

module.exports = PingContextMenu;