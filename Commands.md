# Commands

The plugin has one command, `/foliate`, made of subcommands. Each subcommand is its own class; `RootCommand` assembles them. It is built on Paper's native [Brigadier command API](https://docs.papermc.io/paper/dev/command-api/basics/introduction/), without a command framework.

## Where a subcommand lives

| It is about | It lives in | It is added by |
| --- | --- | --- |
| the plugin as a whole (`info`, `reload`) | `commands/` | the list in `FoliatePlugin#start` |
| one feature (`profile`, `menu`) | that feature's package (`modules/profile/`, `hooks/zmenu/`) | the feature's module, which implements `SubcommandProvider` |

The infrastructure, `RootCommand`, `Subcommand` and `SubcommandProvider`, is in `core/command/` and knows no feature. A feature's subcommand lives with what it acts on: it can use the module's package-private methods instead of an interface made for it, it exists exactly when its module is enabled, and deleting the feature deletes it.

## Add a subcommand

**1. Write its class**, in the package it belongs to. A subcommand about the plugin as a whole goes in `commands/` and is public, with a public constructor, since `FoliatePlugin` creates it from another package. Its permission node is a `PERMISSION` constant next to it:

```java
package dev.foliate.commands;

public final class PingCommand implements Subcommand {

    /** Declared in the plugin.yml with the other nodes. */
    static final String PERMISSION = "foliate.command.ping";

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
        return PERMISSION;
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

A subcommand of a feature goes in that feature's package instead, and stays package-private (`final class`, no `public`): only its module creates it.

**2. Hand it over.** A subcommand of the plugin as a whole goes in the list of `FoliatePlugin#start`:

```java
subcommands.add(new PingCommand(messages));
```

A subcommand of a feature is offered by the feature's module, which implements `SubcommandProvider`. `FoliatePlugin` asks every enabled module for its subcommands once they are all enabled:

```java
public final class HomesModule implements Module, SubcommandProvider {

    @Override
    public List<Subcommand> subcommands() {
        return List.of(new HomeCommand(this, messages));
    }
}
```

**3. Declare its permission** in the `permissions` block of `build.gradle.kts`, which gives it a description and a default. `PluginYmlTest` reads every `PERMISSION` constant (`PERMISSION_OTHERS` and the like included) in `src/main/java` and fails when they and the plugin.yml do not name the same nodes, both ways.

```kotlin
register("foliate.command.ping") {
    description = "Allows /foliate ping."
    default = Permission.Default.TRUE
}
```

**4. Add its messages** to `src/main/resources/messages.yml`, here `command.ping`. A key missing from it is shown as the key itself, with a warning in the console, and `MessageKeysTest` fails.

Nothing else changes: who sees `/foliate` follows from the subcommands' own permissions, which `RootCommand` enforces on top of anything `build` requires. Two subcommands with the same name, or one whose `build` adds no handler, are refused at startup.

### Permission defaults

The `default` of a node in `build.gradle.kts` decides who has it when nobody granted it:

| `default` | Who |
| --- | --- |
| `TRUE` | everyone, console included |
| `OP` | operators and the console |
| `FALSE` | **nobody**, until a permissions plugin grants it: not operators, and not the console either |

`FALSE` is for a command that must be granted deliberately; with it the subcommand is hidden from everyone else, and a player who types it gets an "incorrect argument" error rather than "no permission".

## Arguments

`build` receives the node of the subcommand; add arguments with Brigadier as usual: `IntegerArgumentType.integer(1)` (with a minimum, and optionally a maximum), `StringArgumentType.word()`, `BoolArgumentType.bool()` work as in any Brigadier command, and Paper adds native types such as `ArgumentTypes.player()` (below). `ProfileCommand` (`/foliate profile [player]`) is the worked example:

```java
// /foliate profile: the one who runs it
node.executes(context -> { /* ... */ });
// /foliate profile <player>: another player, with a permission of its own
node.then(Commands.argument("player", StringArgumentType.word())
        .requires(source -> source.getSender().hasPermission(PERMISSION_OTHERS))
        .suggests((context, suggestions) -> { /* the online players */ })
        .executes(context -> { /* ... */ }));
```

What it shows:

- **An optional argument**: the node itself runs without it, and the argument is a child node.
- **A permission on the argument only**: anyone may see their own profile (`foliate.command.profile`, everyone), and `foliate.command.profile.others` (operators) is needed to name a player. The same permission is needed to run the no-argument form as someone else (`/execute as`), otherwise it would be a way around it; that one is checked in `executes`, when the command runs (see [The sender and the executor](#the-sender-and-the-executor)). Without an executor (the console, a command block), there is nobody to show: the command asks for a name. A player the sender cannot see, such as one who vanished, is neither suggested nor found. `requires` on the child hides it from those who may not, but Brigadier asks for the suggestions without applying that requirement: the suggestion provider checks the permission itself.
- **Suggestions**: here the names of the online players that start with what was typed.
- **A read that cannot block**: the handler runs on the region of whoever typed it, so it reads the profile from the module's cache (`ProfileModule#find`, given to the command) and never from the database. It reads another player's name and unique id, which is safe from any thread, and nothing of their body or location; anything more goes through the [schedulers](Scheduling).
- **A subcommand of a feature**: it lives in `modules/profile/`, package-private, and `ProfileModule` offers it from `subcommands()`. It reads the module directly, with no interface made for it, and exists only when the profiles are loaded. See [Architecture](Architecture).
- **Console and `/execute as`**: the executor, read in `executes`, is the player the command runs as. Without one (the console) it asks for a name; as another player, without `foliate.command.profile.others`, it answers that the sender may not see another player's profile.

The argument is a plain word matched with `getPlayerExact`. Paper also offers native argument types such as `ArgumentTypes.player()`, which accept selectors like `@p` and complete names by themselves:

```java
node.then(Commands.argument("player", ArgumentTypes.player()).executes(context -> {
    Player target = context.getArgument("player", PlayerSelectorArgumentResolver.class)
            .resolve(context.getSource())
            .getFirst();
    // ...
    return Command.SINGLE_SUCCESS;
}));
```

A selector is resolved against the world, and on Folia the entities it finds can belong to other regions: if you use one, check what you then touch against [Scheduling](Scheduling). The template's example avoids the question by taking a name.

## The sender and the executor

A command has a **sender**, who typed it, and an **executor**, the entity it runs as. For a player who types it they are the same; `/execute as <player> run foliate ...` changes the executor, and the console has none. Use the executor for what the command acts on, and the sender for permissions and replies.

**Check the executor in `executes`, never in `requires` or `isAvailableTo`.** Brigadier checks requirements while it parses the command, with the source as it was typed; `/execute as` only changes the executor when the command runs. A requirement on the executor therefore sees the sender: it would let `/execute as` get around a check, and refuse a command that would have run as a player. `MenuCommand`, offered by the zMenu hook, opens a menu for the player the command runs as, and checks that there is one when it runs:

```java
node.executes(context -> {
    CommandSourceStack source = context.getSource();
    if (source.getExecutor() instanceof Player player) {
        open.accept(player, MENU);
    } else {
        messages.send(source.getSender(), "command.menu.player-required");
    }
    return Command.SINGLE_SUCCESS;
});
```

Whoever has its permission sees it, the console included. From the console, `foliate menu` answers that only a player can open a menu, and `execute as Alex run foliate menu` opens it for Alex.

A command that reads or **spends something of the executor** (a balance, a home, an inventory) must not let anyone run it as someone else for free: when the executor is not the sender, refuse, or require a permission for it, in `executes`, as `ProfileCommand` does for other players' profiles.

## Subcommands for some senders only

Override `isAvailableTo` to hide a subcommand from senders it makes no sense for: they can neither see nor run it. Like a requirement, it sees the source as typed, before `/execute` changes it, so it depends on the **sender** only. It is evaluated often, every time the server works out which commands a sender has, and from any thread: keep it cheap and free of side effects. A subcommand that only a player may type:

```java
@Override
public boolean isAvailableTo(CommandSourceStack source) {
    return source.getSender() instanceof Player;
}
```

That one is also hidden from the console under `/execute as`, since the console is still the sender. To let the console run a command as a player, leave `isAvailableTo` alone and check the executor in `executes`, as above.

## Threading

A handler runs on the region of whoever typed the command, or on the global region for the console. It may only touch its own sender directly. To act on another player, a location, world state or a file, follow [Scheduling](Scheduling); `ReloadCommand` is a complete example of doing blocking work and reporting back.

## Built-in subcommands

| Subcommand | Permission | Default |
| --- | --- | --- |
| `info` | `foliate.command.info` | operators |
| `reload` | `foliate.command.reload` | operators |
| `profile` | `foliate.command.profile`, and `foliate.command.profile.others` to name a player | everyone, and operators; offered by `ProfileModule`, so it only exists when the database is running |
| `menu` | `foliate.command.menu` | everyone; offered by the zMenu hook, so it only exists when zMenu is installed and the hook started. From the console: `execute as <player> run foliate menu` |
