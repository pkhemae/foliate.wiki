# Commands

The plugin has one command, `/foliate`, made of subcommands. Each subcommand is its own class; `RootCommand` assembles them. It is built on Paper's native [Brigadier command API](https://docs.papermc.io/paper/dev/command-api/basics/introduction/), without a command framework.

## Where a subcommand lives

| It is about | It lives in | It is added by |
| --- | --- | --- |
| the plugin as a whole (`info`, `reload`) | `commands/` | the list in `FoliatePlugin#start` |
| one feature (`profile`, `menu`) | that feature's `command` package (`modules/profile/command/`, `hooks/zmenu/command/`) | the feature's module, which implements `SubcommandProvider` |

The infrastructure, `RootCommand`, `Subcommand` and `SubcommandProvider`, is in `core/command/` and knows no feature. A feature's subcommand lives with what it acts on: it receives what it needs from its module through its constructor, with no interface made for it in `contracts`, it exists exactly when its module is enabled, and deleting the feature deletes it.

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

A subcommand of a feature goes in that feature's `command` package instead (`modules/homes/command/`). It is public as well, with a public constructor, since its module creates it from the package above; but only that module may use it, which `ArchitectureTest` checks. It receives what it needs through its constructor, ideally as functions rather than the module itself, as `HomeCommand` below gets `this::home`. See [Laying out a feature](Architecture#laying-out-a-feature).

**2. Hand it over.** A subcommand of the plugin as a whole goes in the list of `FoliatePlugin#start`:

```java
subcommands.add(new PingCommand(messages));
```

A subcommand of a feature is offered by the feature's module, which implements `SubcommandProvider`. `FoliatePlugin` asks every enabled module for its subcommands once they are all enabled:

```java
public final class HomesModule implements Module, SubcommandProvider {

    @Override
    public List<Subcommand> subcommands() {
        return List.of(new HomeCommand(this::home, messages));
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

### The command typed alone

Typed alone, `/foliate` is incomplete, as any command of the game without its argument. A feature can give it something to do, as a plugin named after its feature would want `/fly` alone to turn flight on: its module returns a subcommand from `bareCommand()`, next to `subcommands()`.

```java
@Override
public @Nullable Subcommand bareCommand() {
    return new FlyCommand(this::find, sessions, messages, schedulers);
}
```

It is a `Subcommand` like the others, named `<Feature>Command`, in the feature's `command` package, with its own `PERMISSION`, and checked the same way: its permission, what its `build` requires, `isAvailableTo`. Its `name()` is never typed. Its `build` calls `executes` and adds nothing else: no argument, no redirect. An argument after the command alone, such as `/fly <player>`, would compete with the subcommands' words (a player named `reload`), so what takes an argument is a subcommand, `/fly toggle <player>`.

Whoever may use a subcommand still sees the command. Typed alone by someone who may not run the bare command, it fails with the game's own "unknown or incomplete command", which `execute store success` and command blocks see as a failure; only their client no longer marks it incomplete while they type, since Brigadier cannot make a node runnable for some players only. One module at most gives a bare command: with two, the plugin refuses to start rather than pick one.

### When arguments are missing

A subcommand typed without all its arguments, `/foliate pay` or `/foliate pay Steve` for a `pay <player> <amount>`, answers with its usage instead of the game's "unknown or incomplete command":

> [Foliate] Usage: /foliate pay <player> <amount>

Nothing to write for it: `RootCommand` reads the usage from the subcommand's own tree, with Brigadier's smart usage, so it never goes stale. It shows only what the sender may use (a branch whose `requires` fails is left out), optional parts in brackets (`/foliate speed <speed> [<player>]`), and one line per way to go on. When nothing that may follow is allowed, the command stays the game's error. The text is `command.usage` in `messages.yml`, given `<usage>`.

The usage names the arguments as `Commands.argument` does, and so does the client while typing: in a plugin in another language, name them in it (`Commands.argument("joueur", ...)`), and give `PlayerTarget` its name too (`new PlayerTarget(server, messages, PERMISSION_OTHERS, "command.stats", "joueur")`).

To add the usage, `RootCommand` copies each subcommand's tree, keeping requirements, suggestions and redirects. One limit: a node reached through a redirect *inside* a subcommand shows no usage. The usage is always written from the command's own name, however it was typed. The client no longer marks such a command incomplete while it is typed, since its node now runs.

### Permission defaults

The `default` of a node in `build.gradle.kts` decides who has it when nobody granted it:

| `default` | Who |
| --- | --- |
| `TRUE` | everyone, console included |
| `OP` | operators and the console |
| `FALSE` | **nobody**, until a permissions plugin grants it: not operators, and not the console either |

`FALSE` is for a command that must be granted deliberately; with it the subcommand is hidden from everyone else, and a player who types it gets an "incorrect argument" error rather than "no permission".

## Arguments

`build` receives the node of the subcommand; add arguments with Brigadier as usual: `IntegerArgumentType.integer(1)` (with a minimum, and optionally a maximum), `StringArgumentType.word()`, `BoolArgumentType.bool()` work as in any Brigadier command, and Paper adds native types such as `ArgumentTypes.player()` (below).

### About yourself or another player

A subcommand of the shape `/foliate <thing> [player]`, which shows something about the player who runs it or about the one named, has many checks to get right. `core.command.PlayerTarget` makes them all, so the subcommand only says what to do for its target. `ProfileCommand` (`/foliate profile [player]`) is the worked example; here a `stats` subcommand:

```java
public final class StatsCommand implements Subcommand {

    /** To see one's own stats. Declared in the plugin.yml with the other nodes. */
    static final String PERMISSION = "foliate.command.stats";

    /** To see another player's stats, by name or by running the command as them. */
    static final String PERMISSION_OTHERS = "foliate.command.stats.others";

    private final Function<UUID, OptionalInt> kills;
    private final MessageService messages;
    private final PlayerTarget target;

    /** @param kills the cached kills of an online player, from the module that keeps them */
    public StatsCommand(Function<UUID, OptionalInt> kills, MessageService messages, Server server) {
        this.kills = kills;
        this.messages = messages;
        this.target = new PlayerTarget(server, messages, PERMISSION_OTHERS, "command.stats");
    }

    @Override
    public String name() {
        return "stats";
    }

    @Override
    public String permission() {
        return PERMISSION;
    }

    @Override
    public void build(LiteralArgumentBuilder<CommandSourceStack> node) {
        target.addTo(node, this::show);
    }

    private void show(CommandSender sender, Player player) {
        OptionalInt count = kills.apply(player.getUniqueId());
        if (count.isEmpty()) {
            // Checked online, but they may have quit since, or not be loaded yet.
            messages.send(sender, "command.stats.not-loaded", Placeholder.unparsed("player", player.getName()));
            return;
        }
        messages.send(
                sender,
                "command.stats.show",
                Placeholder.unparsed("player", player.getName()),
                Placeholder.unparsed("kills", String.valueOf(count.getAsInt())));
    }
}
```

The refusals are messages of the subcommand's own, in the section given to `PlayerTarget`: `name-required`, `unknown` (given `<player>`, the name as typed) and `others-denied`, next to its own messages:

```yaml
command:
  stats:
    show: "<prefix><white><player></white>: <kills> kills"
    not-loaded: "<prefix><red>The stats of <white><player></white> are not loaded yet."
    name-required: "<prefix><red>Name a player: <white>/foliate stats \\<player></white>"
    unknown: "<prefix><red><white><player></white> is not online."
    others-denied: "<prefix><red>You may not see another player's stats."
```

Write the section inline, as a string literal, in `new PlayerTarget(...)`: `MessageKeysTest` finds it there and checks that the three keys are in `messages.yml`. A section held in a constant, or swapped with the permission, fails that test with a message saying so. Both permissions are declared in `build.gradle.kts`, as for any subcommand.

What `PlayerTarget` checks:

- **Without a name**, the target is the executor: the player who typed it, or the one given to `/execute as`. Oneself is always allowed; another player needs the `others` permission. That check is made in `executes`, when the command runs (see [The sender and the executor](#the-sender-and-the-executor)). A source with no player as executor (the console, a command block) gets `name-required`.
- **With a name**, the argument `requires` the `others` permission of the sender, whom `/execute as` does not change. The name is matched whole with `getPlayerExact`, whatever its case. A player who is offline, or whom the sender cannot see (one who vanished), gets `unknown`, as if not online.
- **Suggestions**: the online players whose name starts with what was typed, only to a sender with `others`, and only those the sender can see. Brigadier asks for suggestions without applying the argument's requirement, so the suggestion provider checks the permission itself.

What the action may do:

- It runs on the **sender's region**: the region of the player who typed the command, the global region for the console. It may read the target's name and unique id, which are safe from any thread, and data the plugin keeps by unique id, such as a cache (`ProfileModule#find` for the profile). Anything of the target's body, location or world goes through the target's scheduler (see [Scheduling](Scheduling)).
- The target was online when it was checked, but their quit is handled on their own region, at the same time: a lookup in a cache **must cope with finding nothing**, as the profile command does with its `not-loaded` message.

`addTo` sets the node's `executes` and adds the argument, so the subcommand adds nothing else that executes. In raw Brigadier, it amounts to:

```java
// /foliate stats: the executor, checked when the command runs
node.executes(context -> { /* ... */ });
// /foliate stats <player>: another player, with a permission of its own
node.then(Commands.argument("player", StringArgumentType.word())
        .requires(source -> source.getSender().hasPermission(PERMISSION_OTHERS))
        .suggests(OnlinePlayers.suggestions(server)) // the online players the sender can see
        .executes(context -> { /* ... */ }));
```

`ProfileCommand` also shows **a subcommand of a feature**: it lives in `modules/profile/command/`, and `ProfileModule` offers it from `subcommands()`, giving it `this::find` as the `Function<UUID, Optional<PlayerProfile>>` it reads profiles with. It needs no interface in `contracts`, never sees the module itself, and exists only when the profiles are loaded. See [Architecture](Architecture).

### Other player arguments

For a player argument that is not about "yourself or another", say `/foliate pay <player> <amount>`, `core.command.OnlinePlayers` gives what `PlayerTarget` is built on: the suggestions and the lookup, both limited to the players the sender can see, so a vanished player is never given away.

```java
node.then(Commands.argument("player", StringArgumentType.word())
        .suggests(OnlinePlayers.suggestions(server))
        .executes(context -> {
            CommandSender sender = context.getSource().getSender();
            String typed = StringArgumentType.getString(context, "player");
            Player target = OnlinePlayers.find(server, sender, typed); // null: offline, or hidden from the sender
            // ...
            return Command.SINGLE_SUCCESS;
        }));
```

Answer an unknown and a hidden player with the same message. Only the list of players, their names and who may see whom are read, which is safe from the sender's region; anything of the target goes through its scheduler.

`PlayerTarget` and `OnlinePlayers` take a plain word, matched with `getPlayerExact`. Paper also offers native argument types such as `ArgumentTypes.player()`, which accept selectors like `@p` and complete names by themselves:

```java
node.then(Commands.argument("player", ArgumentTypes.player()).executes(context -> {
    Player target = context.getArgument("player", PlayerSelectorArgumentResolver.class)
            .resolve(context.getSource())
            .getFirst();
    // ...
    return Command.SINGLE_SUCCESS;
}));
```

A selector is resolved against the world, and on Folia the entities it finds can belong to other regions: if you use one, check what you then touch against [Scheduling](Scheduling). `PlayerTarget` avoids the question by taking a name.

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

A command that reads or **spends something of the executor** (a balance, a home, an inventory) must not let anyone run it as someone else for free: when the executor is not the sender, refuse, or require a permission for it, in `executes`. `PlayerTarget` makes that check for a subcommand about a player, such as `ProfileCommand` for other players' profiles (see [About yourself or another player](#about-yourself-or-another-player)).

## Subcommands for some senders only

Override `isAvailableTo` to hide a subcommand from senders it makes no sense for: they can neither see nor run it. Like a requirement, it sees the source as typed, before `/execute` changes it, so it depends on the **sender** only. It is evaluated often, every time the server works out which commands a sender has, and from any thread: keep it cheap and free of side effects. A subcommand that only a player may type:

```java
@Override
public boolean isAvailableTo(CommandSourceStack source) {
    return source.getSender() instanceof Player;
}
```

That one is also hidden from the console under `/execute as`, since the console is still the sender. To let the console run a command as a player, leave `isAvailableTo` alone and check the executor in `executes`, as above.

## When the feature refuses

A rule of the feature, such as "a race cannot start without a course" or "a full race takes no one else", belongs to the domain, and so does its reason. The domain throws `core.message.RefusedException`, with the key of the message that says why and its arguments; the command that asked catches it and tells the sender:

```java
// in the domain
if (racers.size() >= settings.get().maxRacers()) {
    throw new RefusedException("elytra.race.full", Placeholder.unparsed("max", String.valueOf(max)));
}

// in the command
try {
    game.join(player);
} catch (RefusedException refused) {
    messages.send(sender, refused.messageKey(), refused.arguments());
}
```

The rule and its message live together, and no command checks a rule the domain also checks. Write the key inline: `MessageKeysTest` checks that it is in `messages.yml`, and fails on a key held in a variable. The exception is checked and fills no stack trace: it is an answer, not a failure. A task given to a scheduler catches it inside its lambda.

## Threading

A handler runs on the region of whoever typed the command, or on the global region for the console. It may only touch its own sender directly. To act on another player, a location, world state or a file, follow [Scheduling](Scheduling); `ReloadCommand` is a complete example of doing blocking work and reporting back.

## Built-in subcommands

| Subcommand | Permission | Default |
| --- | --- | --- |
| `info` | `foliate.command.info` | operators |
| `reload` | `foliate.command.reload` | operators |
| `profile` | `foliate.command.profile`, and `foliate.command.profile.others` to name a player | everyone, and operators; offered by `ProfileModule`, so it only exists when the database is running |
| `menu` | `foliate.command.menu` | everyone; offered by the zMenu hook, so it only exists when zMenu is installed and the hook started. From the console: `execute as <player> run foliate menu` |
