# Events

A listener is the first thing most plugins add. On Folia it needs three decisions: where the code runs, what it may touch, and how it keeps its state. This page builds one complete example, a module that tells players how many blocks they broke, then tests it. Read [Folia for Bukkit developers](Folia-for-Bukkit-developers) first if "region" is not clear yet.

## Where an event runs

Folia calls an event on the thread of the region that owns what the event is about: a block event on the region of the block, a player event on the region of the player. The consequences:

- **Two events run at the same time** when they are about things in different regions. State shared between handlers must be thread-safe.
- **Inside the handler you may touch what the event is about**, and nothing else. A `BlockBreakEvent` runs on the region of the block; the player who broke it is almost always in the same region, but not always, so talk to them through their own scheduler.
- **Some events are asynchronous** (a player logging in, chat on some servers): they run on other threads and must not touch the world at all. `ProfileModule` loads a profile in the pre-login event for exactly that reason: it is allowed to wait there.

## A module with a listener

A listener is a module that registers itself when it starts and lets go when it stops. This is the whole code (`modules/tally/TallyModule.java`):

```java
public final class TallyModule implements Module, Listener {

    private final Plugin plugin;
    private final Schedulers schedulers;
    private final MessageService messages;
    // Events of different regions run at the same time: a concurrent map, updated atomically.
    private final Map<UUID, Integer> counts = new ConcurrentHashMap<>();

    public TallyModule(Plugin plugin, Schedulers schedulers, MessageService messages) {
        this.plugin = plugin;
        this.schedulers = schedulers;
        this.messages = messages;
    }

    @Override
    public String name() {
        return "tally";
    }

    @Override
    public void enable() {
        plugin.getServer().getPluginManager().registerEvents(this, plugin);
    }

    @Override
    public void disable() {
        HandlerList.unregisterAll(this);
        counts.clear();
    }

    // MONITOR: this only observes. ignoreCancelled: a break another plugin cancelled does not count.
    @EventHandler(priority = EventPriority.MONITOR, ignoreCancelled = true)
    public void onBreak(BlockBreakEvent event) {
        Player player = event.getPlayer();
        int total = counts.merge(player.getUniqueId(), 1, Integer::sum);
        try {
            // The event runs on the region that owns the block. The player is talked to from the
            // region that owns the player, which is not always the same one.
            schedulers.entity(player).executeOrRun(() ->
                    messages.send(player, "tally.broken", Placeholder.unparsed("count", String.valueOf(total))));
        } catch (EntityRetiredException gone) {
            // The player left in the meantime: nobody to tell.
        }
    }

    @EventHandler
    public void onQuit(PlayerQuitEvent event) {
        counts.remove(event.getPlayer().getUniqueId());
    }
}
```

Things worth noticing:

- **`enable` registers, `disable` unregisters.** `HandlerList.unregisterAll(this)` is what makes the module stop listening when the plugin is disabled or the module is turned off.
- **The state is a `ConcurrentHashMap` of immutable values**, updated with `merge`, which is atomic per key. A plain `HashMap` here would corrupt itself under parallel events, and `counts.put(id, counts.get(id) + 1)` would lose updates: read and write in one atomic operation.
- **The state is removed when the player quits**, or the map would grow with every player who ever joined.
- **`executeOrRun` on the player's scheduler** runs the message at once when the handler already is on the player's region, and schedules it otherwise. `EntityRetiredException` means the player left before it could run: see [Folia for Bukkit developers](Folia-for-Bukkit-developers).
- **The text is a message key**, `tally.broken`, not a string: add it to `lang/en.yml` and the other languages (see [Messages](Messages)).
- **No player text is ever parsed as MiniMessage**: `Placeholder.unparsed` for values.

The imports of the module are the ones the code names: `dev.foliate.core.message.MessageService`, `dev.foliate.core.module.Module`, `dev.foliate.core.scheduler.EntityRetiredException` and `Schedulers`, `net.kyori.adventure.text.minimessage.tag.resolver.Placeholder`, and from Bukkit `Player`, `EventHandler`, `EventPriority`, `HandlerList`, `Listener`, `BlockBreakEvent`, `PlayerQuitEvent` and `Plugin`. The package needs a `package-info.java` with `@NullMarked` like every package (a test checks it).

## Register it

In `FoliatePlugin#start`, with the other modules (dependencies first):

```java
modules.register(new TallyModule(this, schedulers, messages));
```

and the message, in `lang/en.yml` and `lang/fr.yml` (a test fails when the two files do not define the same messages):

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
        ConfigService<PluginConfig> config = PluginConfig.service(directory, NOPLogger.NOP_LOGGER);
        config.enable();
        Files.createDirectories(directory.resolve("lang"));
        Files.writeString(directory.resolve("lang/en.yml"), "tally:\n  broken: \"Blocks broken: <count>\"\n");
        MessageService messages = new MessageService(directory, List.of("en", "fr"),
                getClass().getClassLoader()::getResourceAsStream, () -> config.get().defaultLocale(), NOPLogger.NOP_LOGGER);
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
- The messages need a language file: the test writes its own, so that it does not depend on the plugin's texts (a key the file lacks falls back to the built-in text).
- `schedulers.tick(1)` runs what `executeOrRun` scheduled: `ManualSchedulers` never runs a task by itself. To check *which* context the module chose, assert on `schedulers.contextsUsed()`.
- Do not load the real plugin (`MockBukkit.load(FoliatePlugin.class)`) in a test that adds players, unless you want every module of the plugin to react to them. The command tests read the permissions from `plugin.yml` instead; see "Testing a command" in [Testing](Testing).

The test's imports, apart from JUnit and MockBukkit's `MockBukkit`, `ServerMock` and `PlayerMock`: `dev.foliate.PluginConfig`, `dev.foliate.core.config.ConfigService`, `dev.foliate.core.message.MessageService`, `dev.foliate.core.scheduler.ManualSchedulers` (it is in the test sources), `org.slf4j.helpers.NOPLogger`, and Adventure's `PlainTextComponentSerializer`.

## Check it on a real server

Unit tests cannot see a threading mistake. To see your handler run on Folia, start a server and break a block yourself (see [Debugging](Debugging)). To have the connected-client test in CI check something about it, give the module a check in `src/serverTest` (see "Check a module for a connected player" in [Testing](Testing)).

## Which event, which priority

- Prefer **`MONITOR` with `ignoreCancelled = true`** to observe what happened, and never change the event there.
- Use `NORMAL` (the default) or `HIGH` to **change the outcome** (cancel, edit a drop); use `LOWEST` when you must run before others.
- An event that a handler can **cancel** is cancelled for the other plugins too: another plugin may therefore have cancelled it before you.
