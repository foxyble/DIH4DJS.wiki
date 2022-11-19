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
```

## Message Context Menus
```javascript
class PingContextMenu extends ContextCommand.Message {
    constructor() {
        super(Commands.message("ping"));
    }

    async execute(client, interaction) {
        interaction.reply({ content: 'Pong!' })
    }
}

module.exports = PingContextMenu;
```