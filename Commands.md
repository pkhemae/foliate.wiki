# Commands

The plugin has one command, `/foliate`, made of subcommands. Each subcommand is its own class; `RootCommand` assembles them. It is built on Paper's native [Brigadier command API](https://docs.papermc.io/paper/dev/command-api/basics/introduction/), without a command framework.

## Add a subcommand

**1. Write its class.**

```java
public final class PingCommand implements Subcommand {

    private final MessageService messages;

    public PingCommand(MessageService messages) {
        this.messages = messages;
    }

    @Override
    public String name() {
        return "ping";
    }

    @Override
    public String permission() {
        return Permissions.COMMAND_PING;
    }

    @Override
    public void build(LiteralArgumentBuilder<CommandSourceStack> node) {
        node.executes(context -> {
            messages.send(context.getSource().getSender(), "command.ping");
            return Command.SINGLE_SUCCESS;
        });
    }
}
```

**2. Add it to the list** in `FoliatePlugin#start`:

```java
subcommands.add(new PingCommand(messages));
```

**3. Declare its permission**, in `Permissions` and in the `permissions` block of `build.gradle.kts`, which gives it a description and a default. A test fails when the two lists differ.

```java
public static final String COMMAND_PING = "foliate.command.ping";
```

```kotlin
register("foliate.command.ping") {
    description = "Allows /foliate ping."
    default = Permission.Default.TRUE
}
```

**4. Add its messages** to `lang/en.yml` and the other languages, here `command.ping`. A key missing from every language is shown as the key itself, with a warning in the console.

Nothing else changes: who sees `/foliate` follows from the subcommands' own permissions, which `RootCommand` enforces on top of anything `build` requires. Two subcommands with the same name, or one whose `build` adds no handler, are refused at startup.

## Arguments

`build` receives the node of the subcommand; add arguments with Brigadier as usual.

```java
node.then(Commands.argument("player", ArgumentTypes.player()).executes(context -> {
    Player target = context.getArgument("player", PlayerSelectorArgumentResolver.class)
            .resolve(context.getSource())
            .getFirst();
    // ...
    return Command.SINGLE_SUCCESS;
}));
```

## Subcommands for some senders only

Override `isAvailableTo` to hide a subcommand from senders it makes no sense for. `MenuCommand` is only available when the command runs as a player:

```java
@Override
public boolean isAvailableTo(CommandSourceStack source) {
    return source.getExecutor() instanceof Player;
}
```

Use the **executor** for what the command acts on (it differs from the sender under `/execute as`) and the **sender** for permissions and replies.

## Threading

A handler runs on the region of whoever typed the command, or on the global region for the console. It may only touch its own sender directly. To act on another player, a location, world state or a file, follow [Folia threading](Folia-threading); `ReloadCommand` is a complete example of doing blocking work and reporting back.

## Built-in subcommands

| Subcommand | Permission | Default |
| --- | --- | --- |
| `info` | `foliate.command.info` | operators |
| `reload` | `foliate.command.reload` | operators |
| `menu` | `foliate.command.menu` | everyone; only exists when zMenu is installed |
