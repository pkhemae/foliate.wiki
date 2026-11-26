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
    properties: {}
```

Changes to this section apply after a restart. With `enabled: false` the plugin runs without a database and the features that need one turn themselves off. The `mysql` section is only checked when it is used: with SQLite, what is left in it does not stop the server; with MySQL, the host, the database and the username must not be blank.

SQLite runs with foreign keys on, as MySQL always does, so that the same scripts behave the same on both, and with its write-ahead log. While the server runs, the latest writes are in `data.db-wal` next to `data.db`; they are copied into `data.db` when the plugin stops. A backup taken while the server runs must copy both files, or use SQLite's own backup. The write-ahead log needs shared memory, which network filesystems such as NFS may not provide: keep the plugin folder on a local disk.

`properties` passes options to the MySQL driver as they are written, for what the section has no setting of its own: SSL, a time zone, a session variable. See the [Connector/J configuration properties](https://dev.mysql.com/doc/connector-j/en/connector-j-reference-configuration-properties.html) for the list.

```yaml
    properties:
      sslMode: REQUIRED
      connectionTimeZone: UTC
      connectTimeout: 5000
```

Values are read as text, so `true` and `5000` need no quotes; a list or a section is refused, naming the option.

Two options have a default of the plugin's: `connectTimeout` is `10000` and `socketTimeout` is `30000`, in milliseconds. Without them the driver waits forever for a server that stopped answering, and a query in flight would hold its storage thread, and the shutdown, for good. A value set in `properties` replaces the default, as `connectTimeout: 5000` does above.

One option is not yours to change: the plugin sets `useAffectedRows` to `false` after yours, because a save tells "no row to update" from the number of rows its update found. At debug level, HikariCP logs these options and hides only one named `password`: a secret passed here, such as `trustCertificateKeyStorePassword`, would be printed.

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

Work runs in the order it was queued, with one exception: `submitFirst` goes ahead of everything queued with `submit`. It is for a read that someone is waiting for, such as a player's data at login, which must not wait behind the saves of every other player. It still waits for a free thread, but not for the writes queued before it: to read a value that a queued write is about to change, chain the read after that write.

These are the plugin's own threads rather than the server's async scheduler for one reason: the scheduler is unavailable while the plugin shuts down, and these threads let `disable()` wait for the writes still in flight. `disable()` keeps accepting work while it waits, so that what the last jobs chain after them (a player's save behind their previous one) runs too. Once nothing is left, or after 15 seconds, it accepts nothing more and closes the pool: what had not run by then fails through its future, and so does a query still waiting for a server that stopped answering, so that its caller can report it while the server still logs. The console says how many operations were stopped. Closing the pool is waited for 2 seconds at most: a connection stuck in the handshake of a frozen server would hold it longer, and it is left to close in the background.

## Change the schema

Each module keeps its scripts in a folder of its own, `src/main/resources/migrations/<module>/`, and lists them in the order they apply. Add a script to that folder and append it to the list. The database itself knows no table: each module that needs one declares its scripts, as `ProfileModule.MIGRATIONS` does, and `FoliatePlugin.MIGRATIONS` gathers them for `Database`.

```java
// ProfileModule
public static final List<String> MIGRATIONS = List.of("profile/001_create_profiles.sql", "profile/002_add_balance.sql");
```

With two modules that own tables, `FoliatePlugin.MIGRATIONS` joins their lists, in any order. It is a constant so that the upgrade test (below) migrates with exactly what the plugin runs:

```java
// FoliatePlugin
public static final List<String> MIGRATIONS = Stream.of(ProfileModule.MIGRATIONS, ShopModule.MIGRATIONS)
        .flatMap(List::stream)
        .toList();
```

Scripts run once and are recorded **by name** in a history table (`foliate_migrations`): only the scripts missing from it run, each module's in the order of its list. What one module adds never moves another one's scripts. The order of the modules does not matter, since a module never uses another one's tables.

- **Append**, never insert: a missing script listed before one of the same module that already ran stops the start, since it would run in another order than on a new database.
- **Never rename** a script that has shipped: under its new name it would run again. A script the database ran but no module lists is reported in the console.
- **Never edit** one that has shipped: servers that ran it would not run it again.
- Names are unique, compared without case as MySQL does, and at most 191 characters long: checked when the plugin starts.

 Keep them portable across SQLite and MySQL (`ALTER TABLE x ADD COLUMN y BIGINT NOT NULL DEFAULT 0` is), and keep each to one change: MySQL cannot roll back a script that fails halfway. The tests read the same list, so adding a script is one change.

How a script is read:

- Statements end with `;`. A `;` inside a quoted value, `'...'`, `"..."` or `` `...` ``, is part of the value.
- `--` starts a comment to the end of the line, and `/* ... */` is a comment, both outside quotes. A `/*` that is never closed fails the migration, and the start with it, rather than skip the rest of the script.
- A quote inside a value is escaped by doubling it (`'it''s'`), the one way SQLite and MySQL both understand. A backslash is not an escape on SQLite.
- Triggers and stored procedures are not supported: their bodies hold semicolons of their own.

**Changing a column on SQLite** means rebuilding the table: create the new one, copy the rows, drop the old one, rename the new one. With foreign keys on, dropping the old table would delete every row that refers to it. On SQLite the migrations therefore run with foreign keys off, and `PRAGMA foreign_key_check` runs before each script is committed: a script that leaves rows referring to nothing is rolled back and stops the start. MySQL refuses to drop a table that another one refers to: drop the foreign key first there.

### Databases of earlier versions

Every other test starts from an empty database. `DatabaseUpgradeTest` (in the tests of the profile module) starts from the databases that earlier versions left, so that a release cannot break the servers that update to it. Each one is a snapshot, frozen under `src/test/resources/upgrade/<version>/dump.sql`: the output of `sqlite3 data.db .dump`, kept as it is. For each snapshot the test loads the dump into a fresh database, starts `Database` on it with `FoliatePlugin.MIGRATIONS`, and checks that:

- it starts;
- the history holds every migration of this version, and no script that this version neither lists nor retires (a renamed script looks like that);
- the rows of the snapshot come back through the real repository, and a save still works, for a known player and a new one;
- the upgraded database has the columns and indexes of a new one, compared on what the database reports: a migration edited after it shipped fails here.

It runs on SQLite in every build, and on MySQL and MariaDB in the CI job "Storage on ..." (see [Testing](Testing#on-mysql-and-mariadb)). `everySnapshotIsChecked` fails when a folder has no expected rows in `DatabaseUpgradeTest.SNAPSHOTS`, or an entry has no folder.

`src/test/resources/upgrade/README.md` is the procedure: one snapshot per release, written by `UpgradeSnapshotWriter` with rows saved through the plugin's own code, dumped with `sqlite3`, and never edited afterwards. When the test fails on a snapshot, fix the plugin or add a migration: do not change the snapshot.

**Removing a module that had tables**: the old databases keep its history and its tables, and the plugin only warns about the scripts it no longer lists. Add its scripts to `DatabaseUpgradeTest.RETIRED`, remove its rows from `UpgradeSnapshotWriter` and from `SNAPSHOTS`, and leave the snapshots as they are.

## Several servers on one database

The servers of a network can share one MySQL or MariaDB database. Two things would go wrong if nothing took care of them, and the template does:

- **Servers that start together.** Each would find the migrations missing and apply them at the same time as the others. On MySQL and MariaDB the migrations run under a named lock of the database server (`GET_LOCK`, named after a hash of the database's name): one server applies them, the others wait, then find them applied. A server that waits more than 60 seconds gives up, and its database does not start. The connection that waits for the lock is allowed 90 seconds, longer than the `socketTimeout`; the scripts themselves run without a time limit, since a long `ALTER TABLE` cut off by the client would still finish on the server without being recorded. SQLite is a file of one server and takes no lock. The lock is one MySQL server's: on a multi-primary cluster (Galera, Group Replication) each node has its own, and some Galera versions refuse `GET_LOCK`; start the servers one after the other there. Behind ProxySQL or MaxScale the lock pins the backend connection, which is what it needs. Do not set `autoReconnect`: a reconnection in the middle of the migrations drops the lock silently.
- **A new player saved by two servers at once.** A save updates the row, and inserts it when there was none; "upsert" syntax differs between SQLite and MySQL, so it is done in two statements. Between the two, another server can insert the same player, and the insert then fails on the key. `ProfileRepository#save` recognises that error with `SqlErrors.isDuplicateKey` and updates again, instead of losing the save. **Copy this pattern in a repository of your own**: `HomeRepository` below does.

### A player who switches server

Each server keeps its own cache and saves behind it, and nothing hands a player's value from one server to the next. When a player moves from server A to server B, B loads the value at pre-login, which can come before A has saved what the player did there; with a proxy, B's login can even come before A's quit. B then starts from a value one session old, and its saves overwrite what A wrote. For the profile that is a join count one short or an old "last seen"; for a balance it is money lost.

What you can do about it, from the least to the most work:

- **Wait a little** before loading at pre-login on a network, a second or two, so that A's last saves have usually landed. It narrows the window, and guarantees nothing.
- **A version column**: each save writes `version + 1` with `WHERE id = ? AND version = ?`. A save made from a stale value then updates no row, and you know it: load again and apply the change on top. It detects the problem rather than preventing it.
- **A hand-off through the proxy**: A tells B, with plugin messages or a shared channel, when the player's last save is done, and B waits for it before loading. This is the only complete answer, and it needs code on the proxy side.

A value that must never be wrong, such as money, is better kept out of the cache altogether: see "Limits to know" below.

## Per-player data

Any data attached to a player needs the same machinery on Folia, and `core.player.PlayerStore<T>` is that machinery, written once. `ProfileModule` is its first user. The rules it follows:

1. **Load before the player exists.** The pre-login event runs off the tick threads, so it can wait for the database. The read goes ahead of the other players' saves (`submitFirst`): someone is waiting for it. A player whose last save has not started yet (they just quit, or the save waits for a retry while the database is down) starts from that save's value with no read at all: it is what the database will hold once the save lands. A save that failed for a reason not known to pass is the exception, since the database may be refusing that very value; if it is given up, the login loads what is stored. The value waits for the join; a login that never joins (banned, dropped) is forgotten after five minutes, and a join that finds nothing fresh loads the value again in the background, and tries again while the player is online if that load fails.
2. **Read from the cache only.** Events, commands and placeholders read an immutable value from a concurrent map, and never block.
3. **Write behind, in order.** A change replaces the cached value at once and is saved on a storage thread. Every read and write for one player is queued behind the previous one, so a late save can never overwrite a newer one.
4. **Write the latest value only.** A save takes the value as it is when it starts on a storage thread: changes made while it waits join it instead of queuing saves of their own. A thousand changes in a row are one write, and a login waits for that one at most. A read queued behind a waiting save may therefore see a change made after the read was queued, never an older one.
5. **Retry what failed.** A save that fails for a reason known to pass (the database is unreachable, busy, locked, out of space or too slow; `SqlErrors.mayPass` decides) keeps the player's latest value and is tried again: after 250 ms, then twice as long each time, at most 10 seconds apart, until it succeeds. It takes the changes made until the retry starts, and the player's later reads and saves wait behind it, so nothing overtakes it. Any other database error is tried 3 more times, then logged with its stack trace and given up: a save that can never succeed (a broken constraint) must not hold the player's queue, and their logins, forever. An error that is not the database's, such as a bug in the repository, is given up at once.
6. **Never invent data.** When the stored value is not known yet, wait for it: saving a fresh one would erase the real one.
7. **Flush on shutdown.** The last saves are queued like the others, then waited for, 15 seconds at most, before the database closes. What is left then gets the database's own grace period; a save waiting for a retry tries once more at once. The players whose value could not be saved are reported in one warning once every save has ended: how many, and the first ten ids.

An outage does not flood the console: one line when the first player's saves start failing, one when the last one's succeed again. A login refused because the database did not answer is a one-line warning, without a stack trace.

A player who reconnects at once can log in again before the quit of their previous session is saved, so that the new login reads the older value. The store keeps each player's last quit for five minutes, and such a login starts from what that quit saved instead.

Players already online when a store starts (the plugin enabled by Paper's `/reload` or a plugin manager) are loaded at once, as for a join: their session counts from then.

`PlayerStore` is the only public class of `core.player` that a store of yours deals with, with the three interfaces below. It keeps the API (`find`, `update`, `enable`, `disable`), the events, and the flows of a session, and it keeps rules 1, 2 and 6. The others live in package-private classes next to it, which share its one lock rather than having locks of their own:

| Class | What it keeps |
| --- | --- |
| `SaveQueue` | the database side: reads and saves in each player's queue, the coalescing of waiting saves, the retries, the shutdown's flush and its loss report (rules 3, 4, 5 and 7) |
| `PlayerQueues` | the chain of each player's operations, one behind the other (rule 3) |
| `PendingSave` | a waiting save, whose value can change until it starts (rule 4) |
| `Retries` | when to try again and how long to wait: the backoff, the 3 tries for an uncertain error, `SqlErrors.mayPass` |
| `OutageLog` | the two lines of an outage, at its start and at its end |
| `SessionTracker` | the values loaded at pre-login and their five minutes, the recent quits for overlapping logins, the late joins |

The `PlayerStore` Javadoc lists the seven rules, each with a link to the class that keeps it.

Read a profile from anywhere, on any thread:

```java
profiles.find(player.getUniqueId()).ifPresent(profile -> /* ... */);
```

### What a store needs from you

Three small things, none of them about threads:

| You write | It is | What it says |
| --- | --- | --- |
| a **record** implementing `PlayerData` | immutable, with the player's `id()` | what is kept |
| a **`PlayerRepository<T>`** | plain JDBC | `find` and `save` (insert or update) of one player's row. Let the `SQLException` out: the store decides whether to retry it |
| a **`PlayerLifecycle<T>`** | three methods | `create` (a player never seen), `joined` (the value for this session), `left` (the value to save when they quit) |

The profile's lifecycle counts a join and updates the name at `joined`, and records when the player was last seen at `left`. A dataset with nothing to do at those moments returns the value unchanged.

### Extend the profile, or write a store?

- **One more value per player, read with the profile** (a balance, a rank, a counter): extend the profile, below. Six small changes, none in the machinery.
- **An independent dataset** (homes, quest progress, a kit's cooldowns), with its own table: a store of its own, in its own module. It loads and saves independently, fails independently, and goes away with its module.

Do not copy `ProfileModule`: give a new store the three things above.

### Keep another kind of data per player

Here a home per player, whole: a module that owns a store (`modules/homes/`).

**1. The table**, `migrations/homes/001_create_homes.sql`:

```sql
CREATE TABLE foliate_homes (
    id VARCHAR(36) PRIMARY KEY,
    world VARCHAR(64) NOT NULL,
    x DOUBLE NOT NULL,
    y DOUBLE NOT NULL,
    z DOUBLE NOT NULL
);
```

**2. The value**, in a concept of the feature, `modules/homes/home/Home.java`, as `PlayerProfile` is in `modules/profile/player/`: the feature's own package holds its entry point alone (see [Laying out a feature](Architecture#laying-out-a-feature)). It is public, and so is `none`, since the module and the repository use them from their own packages:

```java
public record Home(UUID id, String world, double x, double y, double z) implements PlayerData {

    /** The value of a player who has not set a home yet. */
    public static Home none(UUID id) {
        return new Home(id, "", 0, 0, 0);
    }

    public boolean isSet() {
        return !world.isEmpty();
    }
}
```

**3. The SQL**, in the feature's `storage` package (`modules/homes/storage/HomeRepository.java`), public since the module creates it from the package above, and using `Home` from the concept:

```java
public final class HomeRepository implements PlayerRepository<Home> {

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

    /**
     * Update first: "upsert" syntax differs between SQLite and MySQL. When another server sharing
     * the database inserted the row between the two, the insert fails on the key: update again.
     */
    @Override
    public void save(Connection connection, Home home) throws SQLException {
        if (update(connection, home)) {
            return;
        }
        try (PreparedStatement insert = connection.prepareStatement(
                "INSERT INTO foliate_homes (id, world, x, y, z) VALUES (?, ?, ?, ?, ?)")) {
            insert.setString(1, home.id().toString());
            insert.setString(2, home.world());
            insert.setDouble(3, home.x());
            insert.setDouble(4, home.y());
            insert.setDouble(5, home.z());
            insert.executeUpdate();
        } catch (SQLException e) {
            if (!SqlErrors.isDuplicateKey(e) || !update(connection, home)) {
                throw e;
            }
        }
    }

    /** @return false when there is no row to update */
    private static boolean update(Connection connection, Home home) throws SQLException {
        try (PreparedStatement update =
                connection.prepareStatement("UPDATE foliate_homes SET world = ?, x = ?, y = ?, z = ? WHERE id = ?")) {
            update.setString(1, home.world());
            update.setDouble(2, home.x());
            update.setDouble(3, home.y());
            update.setDouble(4, home.z());
            update.setString(5, home.id().toString());
            return update.executeUpdate() > 0;
        }
    }
}
```

`SqlErrors` is in `core.storage`. On SQLite the duplicate cannot happen: one server writes, and the saves of one player are queued one after the other.

**4. The module**, `modules/homes/HomesModule.java`, which owns the store and starts and stops it:

```java
public final class HomesModule implements Module {

    /** The SQL scripts of this module: append them to the list the plugin gives to the Database. */
    public static final List<String> MIGRATIONS = List.of("homes/001_create_homes.sql");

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
                () -> messages.render("homes.load-failed"), // what a player is told if their data cannot be loaded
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

and the message in `messages.yml`: `homes: load-failed: "<red>Your data could not be loaded. Please try again in a moment."`.

The home commands live in `modules/homes/command/` and `HomesModule` offers them (`SubcommandProvider`, see [Commands](Commands)), handing each what it reads or changes through its constructor, such as `this::home`. Another feature that needs them goes through a narrow interface in `contracts` that `HomesModule` implements (see [Architecture](Architecture)). The tests of the machinery are already written: `PlayerStoreTest` covers what the store guarantees, so yours only test what is yours: here, that a home that was set is kept and survives a return (set it, disconnect the player, add them again, read it back).

### Add a value to the profile

Here a balance. Six small changes, none of them in the machinery:

1. **A script**, `migrations/profile/002_add_balance.sql`: `ALTER TABLE foliate_profiles ADD COLUMN balance BIGINT NOT NULL DEFAULT 0;`, appended to `ProfileModule.MIGRATIONS` as `profile/002_add_balance.sql`.
2. **The record**: add `long balance` to `PlayerProfile` (`modules/profile/player/`), give it a value in `create` (`0`) and keep it in `joined` and `seen` (they copy the other fields), and add a method that makes the changed copy: `public PlayerProfile withBalance(long balance)`.
3. **The SQL**, in `ProfileRepository` (`modules/profile/storage/`): the column in the `SELECT`, the `UPDATE` and the `INSERT`.
4. **What `/foliate profile` shows**, if it should: a line in `ProfileCommand#show` (`modules/profile/command/`) and in the `command.profile.show` message of `messages.yml`.
5. **The tests**, which build profiles with the constructor, so each call site needs the new argument: `ProfileModuleTest` (about ten calls, a `withJoins` helper and an `update` lambda), `ProfileStorageOnMysqlTest`, and `ProfileCommandTest` (its `profile(...)` helper). Let the compiler list them. **`ProfileRepositoryTest` is the one to extend**: give the new field a different value in each profile it saves and reads back. Adding a column shifts the parameter numbers of the `UPDATE` (`update.setLong(2, ...)`), and a column forgotten in the `INSERT`, the `UPDATE` or the `SELECT` fails that test and no other.
6. **Use it**, as below.

### Change a value

Changing a profile is a read, a computation and a write. Two threads doing it at once (two commands on two regions) must not lose either change, and the saves must reach the database in the order of the changes. `ProfileModule#update` does both:

```java
profiles.update(player.getUniqueId(), profile -> profile.withBalance(profile.balance() + 10));
```

It is `PlayerStore#update`, which `ProfileModule` and any other store offer. It returns the new profile, or empty when the player is not online, and can be called from any thread. A command or a listener of the profile lives in `modules/profile/command/` or `modules/profile/listener/`, and is given `update` by `ProfileModule` through its constructor (`this::update`), as `ProfileCommand` is given `this::find`. Another feature does not import `ProfileModule` (a feature never depends on another, see [Architecture](Architecture)): give it a narrow interface in `contracts/profile` that `ProfileModule` implements:

```java
// contracts/profile/Progress.java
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

**A value that changes too often to be saved each time**, such as a countdown that ticks every second, changes with `PlayerStore#updateCached` instead: the same function under the same lock, but only the cache changes. The next `update`, the quit and the shutdown all save the cached value, so nothing is lost but on a crash; to bound that loss, save now and then with `update(id, UnaryOperator.identity())`, from a timer every minute say.

```java
// every second, on the player's timer
store.updateCached(id, data -> data.withRemaining(Math.max(0, data.remaining() - 1)));
// every 60 seconds
store.update(id, UnaryOperator.identity());
```

### Limits to know

- **A crash loses what was not saved yet.** Saves are written behind: a change is in the cache at once and in the database a moment later. `disable()` flushes them, so a normal stop loses nothing while the database answers; a killed process loses the last few moments.
- **An outage keeps the values in memory only.** While the database is unreachable, the latest value of each player whose save failed waits in the server's memory and is written once the database is back. A stop during the outage loses it, and the warning at shutdown names those players.
- **A change that touches two players is two saves.** Paying someone is a debit and a credit, each saved on its own: a crash between them keeps one and not the other. If that matters (money), do it in one transaction with `Database#submit`, on both rows at once, and do not use the cache for those values.
- **The cache holds online players only.** `find` and `update` of an offline player are empty.
- **Servers of a network do not hand a player over.** A player who switches server can start there with a value one session old: see [A player who switches server](#a-player-who-switches-server).

`Database#call` runs a query on the calling thread: it is for startup work such as migrations and for tests that read the database back, never for a tick thread, and never to read what a queued write may be about to change.

## Not verified

The login, join and quit flow runs with a connected client in CI, twice as the same player. Profile storage runs in CI on MySQL 8.4 and MariaDB 11.4 through the same `Database` and migrations as the plugin (`ProfileStorageOnMysqlTest`, which runs only when `FOLIATE_TEST_MYSQL_PORT` points at a server, so a plain `./gradlew build` skips it). The same test starts four `Database`s on one empty database at once and checks the migrations ran once, and makes an insert lose the race to another connection and checks the save is kept. The full plugin on a MySQL or MariaDB server has not been run, nor several real servers sharing one.
