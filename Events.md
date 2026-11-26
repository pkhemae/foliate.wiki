# Events

A listener is the first thing most plugins add. On Folia it needs three decisions: where the code runs, what it may touch, and how it keeps its state. This page builds one complete example, a module that tells players how many blocks they broke, then tests it. Read [Folia for Bukkit developers](Folia-for-Bukkit-developers) first if "region" is not clear yet.

## Where an event runs

Folia calls an event on the thread of the region that owns what the event is about: a block event on the region of the block, a player event on the region of the player. The consequences:

- **Two events run at the same time** when they are about things in different regions. State shared between handlers must be thread-safe.
- **Inside the handler you may touch what the event is about**, and nothing else. A `BlockBreakEvent` runs on the region of the block; the player who broke it is almost always in the same region, but not always, so talk to them through their own scheduler.
- **Some events are asynchronous** (a player logging in, chat on some servers): they run on other threads and must not touch the world at all. `ProfileModule` loads a profile in the pre-login event for exactly that reason: it is allowed to wait there.

## A module with a listener

A feature with a listener is three small classes, laid out as every feature is (see [Laying out a feature](Architecture#laying-out-a-feature)): the domain, which keeps the counts and tells the player; the listener, which turns each event into a call on the domain; and the module, which creates both, registers the listener when it starts and lets go when it stops. The module is alone in the feature's own package; the listener is in the `listener` role, and the domain in a concept named after what it is about, `count`. This is the whole code.

The domain, `modules/tally/count/Tally.java`:

```java
public final class Tally {

    private final Schedulers schedulers;
    private final MessageService messages;
    // Events of different regions run at the same time: a concurrent map, updated atomically.
    private final Map<UUID, Integer> counts = new ConcurrentHashMap<>();

    public Tally(Schedulers schedulers, MessageService messages) {
        this.schedulers = schedulers;
        this.messages = messages;
    }

    /** Counts a block the player broke, and tells them their total. */
    public void broke(Player player) {
        int total = counts.merge(player.getUniqueId(), 1, Integer::sum);
        // The event runs on the region that owns the block. The player is talked to from the
        // region that owns the player, which is not always the same one. Dropped when the player
        // left in the meantime: nobody to tell.
        schedulers.entity(player).executeOrDrop(() ->
                messages.send(player, "tally.broken", Placeholder.unparsed("count", String.valueOf(total))));
    }

    /** Forgets a player who left. */
    public void forget(UUID id) {
        counts.remove(id);
    }

    /** Forgets everyone, when the module stops. */
    public void clear() {
        counts.clear();
    }
}
```

The listener, `modules/tally/listener/TallyListener.java`:

```java
public final class TallyListener implements Listener {

    private final Tally tally;

    public TallyListener(Tally tally) {
        this.tally = tally;
    }

    // MONITOR: this only observes. ignoreCancelled: a break another plugin cancelled does not count.
    @EventHandler(priority = EventPriority.MONITOR, ignoreCancelled = true)
    public void onBreak(BlockBreakEvent event) {
        tally.broke(event.getPlayer());
    }

    @EventHandler
    public void onQuit(PlayerQuitEvent event) {
        tally.forget(event.getPlayer().getUniqueId());
    }
}
```

The module, `modules/tally/TallyModule.java`:

```java
public final class TallyModule implements Module {

    private final Plugin plugin;
    private final Tally tally;
    private final TallyListener listener;

    public TallyModule(Plugin plugin, Schedulers schedulers, MessageService messages) {
        this.plugin = plugin;
        this.tally = new Tally(schedulers, messages);
        this.listener = new TallyListener(tally);
    }

    @Override
    public String name() {
        return "tally";
    }

    @Override
    public void enable() {
        plugin.getServer().getPluginManager().registerEvents(listener, plugin);
    }

    @Override
    public void disable() {
        HandlerList.unregisterAll(listener);
        tally.clear();
    }
}
```

Things worth noticing:

- **`enable` registers, `disable` unregisters.** `HandlerList.unregisterAll(listener)` is what makes the module stop listening when the plugin is disabled or the module is turned off.
- **The listener only passes the event on.** What to count and what to say is the domain's, so it can be read, and tested, without an event. The listener and the domain are public, since they are in different packages, but nothing outside the feature may use them, and neither uses the module: `ArchitectureTest` checks both.
- **The state is a `ConcurrentHashMap` of immutable values**, updated with `merge`, which is atomic per key. A plain `HashMap` here would corrupt itself under parallel events, and `counts.put(id, counts.get(id) + 1)` would lose updates: read and write in one atomic operation.
- **The state is removed when the player quits**, or the map would grow with every player who ever joined.
- **`executeOrDrop` on the player's scheduler** runs the message at once when the handler already is on the player's region, and schedules it otherwise. When the player left before it could run, or the plugin is being disabled, the message is dropped: see [Scheduling](Scheduling#run-work).
- **The text is a message key**, `tally.broken`, not a string: add it to `messages.yml` (see [Messages](Messages)).
- **No player text is ever parsed as MiniMessage**: `Placeholder.unparsed` for values.

The imports are the ones the code names. `Tally`: `dev.foliate.core.message.MessageService`, `dev.foliate.core.scheduler.Schedulers`, `net.kyori.adventure.text.minimessage.tag.resolver.Placeholder`, Bukkit's `Player`, and `Map`, `UUID` and `ConcurrentHashMap`. `TallyListener`: `dev.foliate.modules.tally.count.Tally`, and from Bukkit `EventHandler`, `EventPriority`, `Listener`, `BlockBreakEvent` and `PlayerQuitEvent`. `TallyModule`: `dev.foliate.core.module.Module`, `MessageService`, `Schedulers`, `dev.foliate.modules.tally.count.Tally`, `dev.foliate.modules.tally.listener.TallyListener`, and from Bukkit `HandlerList` and `Plugin`. Each of the three packages needs a `package-info.java` with `@NullMarked` like every package (a test checks it).

## Register it

In `FoliatePlugin#start`, with the other modules (dependencies first):

```java
modules.register(new TallyModule(this, schedulers, messages));
```

and the message, in `src/main/resources/messages.yml` (`MessageKeysTest` fails when a key the code sends is missing from it):

```yaml
tally:
  broken: "<prefix><gray>Blocks broken: <white><count>"
```

A feature with settings gets its own settings class and section: see [Configuration](Configuration).

## Test it

MockBukkit fires events on one thread, and `ManualSchedulers` runs scheduled work when the test says so (see [Testing](Testing)):

```java
class TallyModuleTest {

    @TempDir
    Path directory;

    private ServerMock server;
    private final ManualSchedulers schedulers = new ManualSchedulers();
    private TallyModule tally;

    @BeforeEach
    void setUp() throws Exception {
        server = MockBukkit.mock();
        Plugin plugin = MockBukkit.createMockPlugin();
        Files.writeString(directory.resolve("messages.yml"), "tally:\n  broken: \"Blocks broken: <count>\"\n");
        MessageService messages = new MessageService(
                directory, getClass().getClassLoader()::getResourceAsStream, NOPLogger.NOP_LOGGER);
        messages.enable();
        tally = new TallyModule(plugin, schedulers, messages);
        tally.enable();
    }

    @AfterEach
    void tearDown() {
        MockBukkit.unmock();
    }

    @Test
    void playerIsToldHowManyBlocksTheyBroke() {
        PlayerMock player = server.addPlayer("Alex");
        Block block = server.addSimpleWorld("world").getBlockAt(0, 64, 0);
        block.setType(Material.STONE);

        server.getPluginManager().callEvent(new BlockBreakEvent(block, player));
        server.getPluginManager().callEvent(new BlockBreakEvent(block, player));
        schedulers.tick(1);

        assertEquals("Blocks broken: 1", plain(player.nextComponentMessage()));
        assertEquals("Blocks broken: 2", plain(player.nextComponentMessage()));
        assertNull(player.nextComponentMessage());
    }

    private static String plain(Component component) {
        return PlainTextComponentSerializer.plainText().serialize(component);
    }
}
```

A few details of this test:

- `MockBukkit.createMockPlugin()` is the `Plugin` the module registers its listener with. The listener is real: `callEvent` reaches it.
- The messages need a `messages.yml`: the test writes its own in the plugin folder it gives `MessageService`, so that it does not depend on the plugin's texts (a key the file lacks falls back to the built-in text).
- `schedulers.tick(1)` runs what `executeOrDrop` scheduled: `ManualSchedulers` never runs a task by itself. To check *which* context the module chose, assert on `schedulers.contextsUsed()`.
- Do not load the real plugin (`MockBukkit.load(FoliatePlugin.class)`) in a test that adds players, unless you want every module of the plugin to react to them. The command tests read the permissions from `plugin.yml` instead; see "Testing a command" in [Testing](Testing).

The test's imports, apart from JUnit and MockBukkit's `MockBukkit`, `ServerMock` and `PlayerMock`: `java.nio.file.Files` and `Path`, `dev.foliate.core.message.MessageService`, `dev.foliate.core.scheduler.ManualSchedulers` (it is in the test sources), `org.slf4j.helpers.NOPLogger`, from Bukkit `Plugin`, `Block`, `Material` and `BlockBreakEvent`, and Adventure's `Component` and `PlainTextComponentSerializer`.

## Check it on a real server

Unit tests cannot see a threading mistake. To see your handler run on Folia, start a server and break a block yourself (see [Debugging](Debugging)). To have the connected-client test in CI check something about it, give the module a check in `src/serverTest` (see "Check a module for a connected player" in [Testing](Testing)).

## Which event, which priority

- Prefer **`MONITOR` with `ignoreCancelled = true`** to observe what happened, and never change the event there.
- Use `NORMAL` (the default) or `HIGH` to **change the outcome** (cancel, edit a drop); use `LOWEST` when you must run before others.
- An event that a handler can **cancel** is cancelled for the other plugins too: another plugin may therefore have cancelled it before you.
