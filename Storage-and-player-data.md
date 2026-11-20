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

`ProfileModule` is the pattern for any data attached to a player. Its rules:

1. **Load before the player exists.** The pre-login event runs off the tick threads, so it can wait for the database. The profile waits for the join; a login that never joins (banned, dropped) is forgotten after five minutes, and a join that finds nothing fresh loads the profile again in the background.
2. **Read from the cache only.** Events, commands and placeholders read an immutable profile from a concurrent map, and never block.
3. **Write behind, in order.** A change replaces the cached profile at once and is saved on a storage thread. Every read and write for one player is queued behind the previous one, so a late save can never overwrite a newer one.
4. **Never invent data.** When the stored profile is not known yet, wait for it: saving a fresh one would erase the real one.
5. **Flush on shutdown.** The last saves are queued like the others, then waited for, before the database closes.

Read a profile from anywhere, on any thread:

```java
profiles.find(player.getUniqueId()).ifPresent(profile -> /* ... */);
```

### Extend it or copy it?

The machinery is about three hundred lines: the pre-login load, the cache, the ordered saves, the shutdown flush. **Do not copy it.** One more value per player belongs in the profile: extend it. A table that is not one row per player (a shop's items, a log) is a new module with its own table and migration, which does not need the player cache.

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

It returns the new profile, or empty when the player is not online, and can be called from any thread. A command or a listener does not import `ProfileModule` (a feature never depends on another, see [Architecture](Architecture)): give them a narrow interface in `core/profile` that `ProfileModule` implements, as `ProfileLookup` does for reading:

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
