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

Add a script to `src/main/resources/migrations/` and its name to the list `FoliatePlugin` gives to `Database`. The database itself knows no table: each part of the plugin that needs one declares its script, as `ProfileModule.MIGRATION` does.

```java
new Database(getDataPath(), () -> config.get().storage(),
        List.of(ProfileModule.MIGRATION, "002_add_balance.sql"), getSLF4JLogger());
```

Scripts run once, in order, and are recorded in a history table. Never edit a script that has shipped. Keep them portable across SQLite and MySQL, and keep each to one change: MySQL cannot roll back a script that fails halfway.

## Per-player data

`ProfileModule` is the pattern to copy for any data attached to a player:

1. **Load before the player exists.** The pre-login event runs off the tick threads, so it can wait for the database. The profile waits for the join; a login that never joins (banned, dropped) is forgotten after five minutes, and a join that finds nothing fresh loads the profile again in the background.
2. **Read from the cache only.** Events, commands and placeholders read an immutable profile from a concurrent map, and never block.
3. **Write behind, in order.** A change replaces the cached profile at once and is saved on a storage thread. Every read and write for one player is queued behind the previous one, so a late save can never overwrite a newer one.
4. **Never invent data.** When the stored profile is not known yet, wait for it: saving a fresh one would erase the real one.
5. **Flush on shutdown.** The last saves are queued like the others, then waited for, before the database closes.

Read a profile from anywhere:

```java
profiles.find(player.getUniqueId()).ifPresent(profile -> /* ... */);
```

A profile is immutable: to change it, make a new one and save it, as `PlayerProfile#joined` does.

## Not verified

The login, join and quit flow runs with a connected client in CI, twice as the same player. Profile storage runs in CI on MySQL 8.4 and MariaDB 11.4 through the same `Database` and migrations as the plugin (`ProfileStorageOnMysqlTest`, which runs only when `FOLIATE_TEST_MYSQL_PORT` points at a server, so a plain `./gradlew build` skips it). The full plugin on a MySQL or MariaDB server has not been run.
