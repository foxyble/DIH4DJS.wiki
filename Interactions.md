# Slash Commands
DIH4DJS makes it quite easy to create Slash Commands.
Just let your class extends the [`SlashCommand`](https://github.com/OoP1nk/DIH4DJS/blob/main/src/interactions/commands/application/SlashCommand.ts#L30). class, and you're basically ready to go. Everything about the command itself, like the `CommandData`, must be set in the constructor.
```javascript
class TestCommand extends SlashCommand {
    constructor() {
        super(Commands.slash("test", "OMG! Test command."), {
              registrationType: RegistrationType.Guild
        });
    }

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
        super(Commands.slash("apple", "even more yummy"), ApplicationCommandOptionType.Subcommand);
    }

    execute(client, interaction) {
        // Logic here
    }
}

module.exports = AppleSubcommand;
```
Subcommands work just like regular Slash Commands.

The only difference is that a Subcommand must extend [`SlashCommand.Subcommand`](https://github.com/OoP1nk/DIH4DJS/blob/main/src/interactions/commands/application/SlashCommand.ts#L82) instead of [`SlashCommand`](https://github.com/OoP1nk/DIH4DJS/blob/main/src/interactions/commands/application/SlashCommand.ts#L30).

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
            SlashCommand.SubcommandGroup.of(Commands.slash("red", "The fruits colour", ApplicationCommandOptionType.SubcommandGroup), new AppleSubcommand(), new CherrySubcommand()),
            SlashCommand.SubcommandGroup.of(Commands.slash("yellow", "The fruits colour", ApplicationCommandOptionType.SubcommandGroup), new BananaSubcommand(), new LemonSubcommand())
        );
    }
}

module.exports = FruitsCommand;
```
`/fruits red apple`
```javascript
class AppleSubcommand extends SlashCommand.Subcommand {
    constructor() {
        super(Commands.slash("apple", "even more yummy", , ApplicationCommandOptionType.Subcommand));
    }

    execute(client, interaction) {
        interaction.reply({ content: "Apples are red" });
    }
}

module.exports = AppleSubcommand;
```

# Context Commands
The process of creating Context Menu Commands is very similar to Slash Commands. First, you have to define what type of Context Command it is, by either extending [`ContextCommand.User`](https://github.com/OoP1nk/DIH4DJS/blob/main/src/interactions/commands/application/ContextCommand.ts#L27) or [`ContextCommnad.Message`](https://github.com/OoP1nk/DIH4DJS/blob/main/src/interactions/commands/application/ContextCommand.ts#L28).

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
```

# Interaction/Component Handlers
When wanting to handle interactions like button events, there's more than one way in doing it.

1. Handling the interaction within a command:
```javascript
class PollCommand extends SlashCommand {
    constructor() {
        super(Commands.slash("test", "OMG! Test command."), {
              components: {
                  handledButtonIds: ["poll"]
              }
        });
    }

    execute(client, interaction) {
        const optionBtn = new ButtonBuilder().setStyle(ComponentIdBuilder.build("poll", 0)).setLabel('Vote').setStyle(ButtonStyle.Primary);
        const row = new ActionRowBuilder().addComponents(optionBtn);
        interaction.reply({ content: 'If you are cool, vote!', components: [row] })
    }
   
    handleButton(buttonInteraction) {
        interaction.reply({ content: 'Added vote', emphemeral: true });
    }
}

module.exports = PollCommand;
```

2. Having a second class extending the [`ComponentHandler`](https://github.com/OoP1nk/DIH4DJS/blob/main/src/interactions/ComponentHandler.ts) class:
```javascript
class PollHandler extends ComponentHandler {
    constructor() {
        super({
            handledButtonIds: ["poll"]
        });
    }
   
    handleButton(buttonInteraction) {
        interaction.reply({ content: 'Added vote', emphemeral: true });
    }
}

module.exports = PollCommand;
```
The same works for [`SelectMenu`](https://discord.js.org/#/docs/builders/main/class/SelectMenuBuilder)s & [`Modal`](https://discord.js.org/#/docs/builders/main/class/ModalBuilder)s

It is highly recommended to use the [`ComponentIdBuilder#build`](https://github.com/OoP1nk/DIH4DJS/blob/main/src/utils/ComponentIdBuilder.ts#L48) when mapping component ids however it is not necessary. 