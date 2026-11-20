# Storage and player data

## The database

`Database` is a connection pool plus the threads queries run on. It uses SQLite out of the box, a file in the plugin folder, and MySQL or MariaDB by configuration:

```yaml
storage:
  enabled: true
  type: SQLITE   # or MYSQL
  mysql:
    host: localhost
    port: 3306
    database: foliate
    username: foliate
    password: ''
    pool-size: 4
```

Changes to this section apply after a restart. With `enabled: false` the plugin runs without a database and the features that need one turn themselves off.

## Run a query

Queries block, so they never run on a tick thread. `submit` runs them on dedicated storage threads and returns a future:

```java
database.submit(connection -> {
    try (PreparedStatement count = connection.prepareStatement("SELECT COUNT(*) FROM foliate_profiles");
            ResultSet rows = count.executeQuery()) {
        rows.next();
        return rows.getInt(1);
    }
}).thenAccept(total -> /* ... */);
```

These are the plugin's own threads rather than the server's async scheduler for one reason: the scheduler is unavailable while the plugin shuts down, and these threads let `disable()` wait for the writes still in flight.

## Change the schema

Add a script to `src/main/resources/migrations/` and append its name to the list of the module that owns the table. The database itself knows no table: each part of the plugin that needs one declares its scripts, as `ProfileModule.MIGRATIONS` does, and `FoliatePlugin` gives `Database` all of them.

```java
// ProfileModule
public static final List<String> MIGRATIONS = List.of("001_create_profiles.sql", "002_add_balance.sql");
```

With two modules that own tables, `FoliatePlugin` joins their lists:

```java
List<String> migrations = Stream.of(ProfileModule.MIGRATIONS, ShopModule.MIGRATIONS)
        .flatMap(List::stream)
        .toList();
Database database = new Database(getDataPath(), () -> config.get().storage(), migrations, getSLF4JLogger());
```

Scripts run once, in order, and are recorded in a history table by their **position** in the list: append, and never reorder or insert before a script that has shipped. Never edit one that has shipped. Keep them portable across SQLite and MySQL (`ALTER TABLE x ADD COLUMN y BIGINT NOT NULL DEFAULT 0` is), and keep each to one change: MySQL cannot roll back a script that fails halfway. The tests read the same list, so adding a script is one change.

## Per-player data

Any data attached to a player needs the same machinery on Folia, and `core.player.PlayerStore<T>` is that machinery, written once. `ProfileModule` is its first user. The rules it follows:

1. **Load before the player exists.** The pre-login event runs off the tick threads, so it can wait for the database. The value waits for the join; a login that never joins (banned, dropped) is forgotten after five minutes, and a join that finds nothing fresh loads the value again in the background.
2. **Read from the cache only.** Events, commands and placeholders read an immutable value from a concurrent map, and never block.
3. **Write behind, in order.** A change replaces the cached value at once and is saved on a storage thread. Every read and write for one player is queued behind the previous one, so a late save can never overwrite a newer one.
4. **Never invent data.** When the stored value is not known yet, wait for it: saving a fresh one would erase the real one.
5. **Flush on shutdown.** The last saves are queued like the others, then waited for, before the database closes.

Read a profile from anywhere, on any thread:

```java
profiles.find(player.getUniqueId()).ifPresent(profile -> /* ... */);
```

### What a store needs from you

Three small things, none of them about threads:

| You write | It is | What it says |
| --- | --- | --- |
| a **record** implementing `PlayerData` | immutable, with the player's `id()` | what is kept |
| a **`PlayerRepository<T>`** | plain JDBC | `find` and `save` (insert or update) of one player's row |
| a **`PlayerLifecycle<T>`** | three methods | `create` (a player never seen), `joined` (the value for this session), `left` (the value to save when they quit) |

The profile's lifecycle counts a join and updates the name at `joined`, and records when the player was last seen at `left`. A dataset with nothing to do at those moments returns the value unchanged.

### Extend the profile, or write a store?

- **One more value per player, read with the profile** (a balance, a rank, a counter): extend the profile, below. Six small changes, none in the machinery.
- **An independent dataset** (homes, quest progress, a kit's cooldowns), with its own table: a store of its own, in its own module. It loads and saves independently, fails independently, and goes away with its module.

Do not copy `ProfileModule`: give a new store the three things above.

### Keep another kind of data per player

Here a home per player, whole: a module that owns a store (`modules/homes/`).

**1. The table**, `migrations/002_create_homes.sql`:

```sql
CREATE TABLE foliate_homes (
    id VARCHAR(36) PRIMARY KEY,
    world VARCHAR(64) NOT NULL,
    x DOUBLE NOT NULL,
    y DOUBLE NOT NULL,
    z DOUBLE NOT NULL
);
```

**2. The value:**

```java
public record Home(UUID id, String world, double x, double y, double z) implements PlayerData {

    /** The value of a player who has not set a home yet. */
    static Home none(UUID id) {
        return new Home(id, "", 0, 0, 0);
    }

    public boolean isSet() {
        return !world.isEmpty();
    }
}
```

**3. The SQL:**

```java
final class HomeRepository implements PlayerRepository<Home> {

    @Override
    public Optional<Home> find(Connection connection, UUID id) throws SQLException {
        try (PreparedStatement select =
                connection.prepareStatement("SELECT world, x, y, z FROM foliate_homes WHERE id = ?")) {
            select.setString(1, id.toString());
            try (ResultSet row = select.executeQuery()) {
                return row.next()
                        ? Optional.of(new Home(id, row.getString("world"), row.getDouble("x"), row.getDouble("y"), row.getDouble("z")))
                        : Optional.empty();
            }
        }
    }

    /** Update first: "upsert" syntax differs between SQLite and MySQL. */
    @Override
    public void save(Connection connection, Home home) throws SQLException {
        try (PreparedStatement update =
                connection.prepareStatement("UPDATE foliate_homes SET world = ?, x = ?, y = ?, z = ? WHERE id = ?")) {
            update.setString(1, home.world());
            update.setDouble(2, home.x());
            update.setDouble(3, home.y());
            update.setDouble(4, home.z());
            update.setString(5, home.id().toString());
            if (update.executeUpdate() > 0) {
                return;
            }
        }
        try (PreparedStatement insert = connection.prepareStatement(
                "INSERT INTO foliate_homes (id, world, x, y, z) VALUES (?, ?, ?, ?, ?)")) {
            insert.setString(1, home.id().toString());
            insert.setString(2, home.world());
            insert.setDouble(3, home.x());
            insert.setDouble(4, home.y());
            insert.setDouble(5, home.z());
            insert.executeUpdate();
        }
    }
}
```

**4. The module**, which owns the store and starts and stops it:

```java
public final class HomesModule implements Module {

    /** The SQL scripts of this module: append them to the list the plugin gives to the Database. */
    public static final List<String> MIGRATIONS = List.of("002_create_homes.sql");

    private final Database database;
    private final PlayerStore<Home> store;

    public HomesModule(Plugin plugin, Database database, MessageService messages, Logger logger, Clock clock) {
        this.database = database;
        this.store = new PlayerStore<>(
                "home",
                plugin,
                database,
                new HomeRepository(),
                new PlayerLifecycle<>() {
                    @Override
                    public Home create(UUID id, String name, long now) {
                        return Home.none(id);
                    }

                    @Override
                    public Home joined(Home stored, String name, long now) {
                        return stored; // nothing to update when they join
                    }

                    @Override
                    public Home left(Home session, long now) {
                        return session; // nor when they leave
                    }
                },
                () -> messages.render(Locale.ROOT, "homes.load-failed"), // what a player is told if their data cannot be loaded
                logger,
                clock);
    }

    @Override
    public String name() {
        return "homes";
    }

    @Override
    public void enable() throws ModuleSkippedException {
        if (!database.isRunning()) {
            throw new ModuleSkippedException("it needs the database, which is not running");
        }
        store.enable();
    }

    @Override
    public void disable() {
        store.disable();
    }

    /** The home of an online player, when they have set one. Safe from any thread, never blocks. */
    public Optional<Home> home(UUID id) {
        return store.find(id).filter(Home::isSet);
    }

    /** Sets the home of an online player to a location. Safe from any thread, never blocks. */
    public boolean set(UUID id, Location where) {
        String world = where.getWorld().getName();
        return store.update(id, home -> new Home(id, world, where.getX(), where.getY(), where.getZ())).isPresent();
    }
}
```

**5. Wire it** in `FoliatePlugin#start`, after the database. `Database` takes one list of scripts, in order, whatever module owns them:

```java
List<String> migrations = Stream.of(ProfileModule.MIGRATIONS, HomesModule.MIGRATIONS)
        .flatMap(List::stream)
        .toList();
Database database = new Database(getDataPath(), () -> config.get().storage(), migrations, getSLF4JLogger());
modules.register(database);
// ...
modules.register(new HomesModule(this, database, messages, getSLF4JLogger(), Clock.systemUTC()));
```

and the message in `lang/en.yml` and `lang/fr.yml`: `homes: load-failed: "<red>Your data could not be loaded. Please try again in a moment."`.

A command or a listener reads and changes homes through a narrow interface of `core` that `HomesModule` implements, like `ProfileLookup` (see [Architecture](Architecture)); and the tests of the machinery are already written: `PlayerStoreTest` covers what the store guarantees, so yours only test what is yours: here, that a home that was set is kept and survives a return (set it, disconnect the player, add them again, read it back).

### Add a value to the profile

Here a balance. Six small changes, none of them in the machinery:

1. **A script**, `migrations/002_add_balance.sql`: `ALTER TABLE foliate_profiles ADD COLUMN balance BIGINT NOT NULL DEFAULT 0;`, appended to `ProfileModule.MIGRATIONS`.
2. **The record**: add `long balance` to `PlayerProfile`, give it a value in `create` (`0`) and keep it in `joined` and `seen` (they copy the other fields), and add a method that makes the changed copy: `public PlayerProfile withBalance(long balance)`.
3. **The SQL**, in `ProfileRepository`: the column in the `SELECT`, the `UPDATE` and the `INSERT`.
4. **What commands may show**, if they do: add it to `ProfileSummary` in `core/profile` and to `ProfileModule#lookup`.
5. **The tests**, which build profiles with the constructor and with `new ProfileSummary(...)`, so each call site needs the new argument: `ProfileModuleTest` (about ten calls, a `withJoins` helper and an `update` lambda), `ProfileStorageOnMysqlTest`, and `RootCommandTest` (`ProfileSummary`). Let the compiler list them. **`ProfileRepositoryTest` is the one to extend**: give the new field a different value in each profile it saves and reads back. Adding a column shifts the parameter numbers of the `UPDATE` (`update.setLong(2, ...)`), and a column forgotten in the `INSERT`, the `UPDATE` or the `SELECT` fails that test and no other.
6. **Use it**, as below.

### Change a value

Changing a profile is a read, a computation and a write. Two threads doing it at once (two commands on two regions) must not lose either change, and the saves must reach the database in the order of the changes. `ProfileModule#update` does both:

```java
profiles.update(player.getUniqueId(), profile -> profile.withBalance(profile.balance() + 10));
```

It is `PlayerStore#update`, which `ProfileModule` and any other store offer. It returns the new profile, or empty when the player is not online, and can be called from any thread. A command or a listener does not import `ProfileModule` (a feature never depends on another, see [Architecture](Architecture)): give them a narrow interface in `core/profile` that `ProfileModule` implements, as `ProfileLookup` does for reading:

```java
// core/profile/Progress.java
public interface Progress {
    /** Adds to the progress of an online player; returns the new total, or empty when they are not online. */
    OptionalInt add(UUID id, int amount);
}

// ProfileModule implements Progress
@Override
public OptionalInt add(UUID id, int amount) {
    return update(id, profile -> profile.withProgress(profile.progress() + amount))
            .map(profile -> OptionalInt.of(profile.progress()))
            .orElseGet(OptionalInt::empty);
}
```

Then `FoliatePlugin` hands the module to the command through that interface. Do not write `find` then `put`: another thread can change the profile in between, and that change is lost. The function runs under a lock and may be called while others wait: keep it quick, and do not block or call other modules in it.

### Limits to know

- **A crash loses what was not saved yet.** Saves are written behind: a change is in the cache at once and in the database a moment later. `disable()` flushes them, so a normal stop loses nothing; a killed process loses the last few moments.
- **A change that touches two players is two saves.** Paying someone is a debit and a credit, each saved on its own: a crash between them keeps one and not the other. If that matters (money), do it in one transaction with `Database#submit`, on both rows at once, and do not use the cache for those values.
- **The cache holds online players only.** `find` and `update` of an offline player are empty.

`Database#call` runs a query on the calling thread: it is for startup work such as migrations and for tests that read the database back, never for a tick thread, and never to read what a queued write may be about to change.

## Not verified

The login, join and quit flow runs with a connected client in CI, twice as the same player. Profile storage runs in CI on MySQL 8.4 and MariaDB 11.4 through the same `Database` and migrations as the plugin (`ProfileStorageOnMysqlTest`, which runs only when `FOLIATE_TEST_MYSQL_PORT` points at a server, so a plain `./gradlew build` skips it). The full plugin on a MySQL or MariaDB server has not been run.
