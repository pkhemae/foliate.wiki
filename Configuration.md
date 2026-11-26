# Configuration

`config.yml` is one file, but each part of the plugin owns its own section: a settings class that belongs to the part that uses it, such as `ScoreboardSettings` in `modules/scoreboard/config` (a feature's settings are in its `config` package, the only one besides its entry point that the rest of the plugin may see) or `StorageSettings` in `core/storage`. `PluginConfig`, next to `FoliatePlugin`, only composes these sections into the file. The file is generated from the classes, comments included, so they are the single place to edit.

## Add a setting

To a part that already has settings, add a field to its class:

```java
// modules/scoreboard/config/ScoreboardSettings.java
@Comment("Seconds a player must wait between two uses.")
private int cooldownSeconds = 30;

public int cooldownSeconds() {
    return cooldownSeconds;
}
```

On the next start, every server's `config.yml` gains `cooldown-seconds: 30` with its comment, in that section. A setting that belongs to no module goes in `PluginConfig` itself.

Fields cannot be `final` (the library sets them by reflection), so there are no setters: a configuration is never modified after it is loaded. A getter of a collection must return a copy (`List.copyOf`).

## Add a section for a new module

1. Write its settings class, `<Feature>Settings` in the feature's `config` package (`modules/greeting/config/GreetingSettings.java`), annotated with `@Configuration`, with a public constructor. Give it a public `validate()` if it has rules.
2. Add a field to `PluginConfig`, its getter, and a call to `validate()` in `PluginConfig#validate`:

   ```java
   private GreetingSettings greeting = new GreetingSettings();
   ```

3. Give the module a supplier of its settings when `FoliatePlugin` creates it:

   ```java
   modules.register(new GreetingModule(() -> config.get().greeting(), messages));
   ```

## A file of its own

Settings that do not belong in `config.yml`, such as a long list of rewards, can have a file of their own. Its class is written like `PluginConfig`: annotated with `@Configuration`, implementing `ConfigRoot`, with a `configVersion` field and a `validate()`. Create one `ConfigService` per file in `FoliatePlugin#start`, and register it before the modules that read it:

```java
ConfigService<RewardsConfig> rewards = new ConfigService<>(
        getDataPath(), "rewards.yml", getSLF4JLogger(), RewardsConfig.class, RewardsConfig::new, List.of(), "Foliate rewards.");
modules.register(rewards);
modules.register(new RewardsModule(() -> rewards.get().daily(), messages));
```

The name must be a `.yml` file directly in the plugin folder. Each service is a module of its own, named after its file: `config` for `config.yml`, `config:rewards` for `rewards.yml`, so it never takes the name of a feature. Like `config.yml`, the file is required (a broken one stops the start), reloads with `/foliate reload`, and has its own migrations (the `List.of()` above). `PluginConfigTest` only holds `config.yml` still: give the new file a test of its own if you want the same.

Two services may load at the same time. The `ModuleManager` enables and reloads modules one at a time, but a file reloaded by a command of its own, outside it, could meet another load. ConfigLib is not safe for that: every file of the plugin goes through the same objects of the library, which keep what they are working on in fields. So `ConfigService` holds one lock, shared by every service, around ConfigLib's reading and writing only; the file itself is read, written and validated outside it. Two loads of the **same** service at once are not covered: both would write the same file. Reload a file from one place at a time.

## Update the reference file

The file a fresh install gets is the contract with administrators, and a test holds it still: `PluginConfigTest#freshInstallWritesTheReferenceFile` compares it with `src/test/resources/config-reference.yml`. **Adding, renaming or re-documenting a setting makes that test fail until the reference follows**, with a long "expected / but was" of YAML. Update it so:

1. delete `run/plugins/<YourPlugin>/config.yml`, start `./gradlew runFolia` once, and stop it;
2. copy the generated `config.yml` over `src/test/resources/config-reference.yml`;
3. read the diff: it must show your setting and nothing else.

A test that names a default value you changed (grep for it) fails for the same reason.

## Read a setting

A module holds the supplier and reads it each time it needs a value:

```java
int seconds = settings.get().cooldownSeconds();
```

Do not keep the result in a field: reading at use is what makes `/foliate reload` take effect. It is safe from any thread. A module never sees the whole configuration, only its own section, which is what lets you remove a module by deleting its package.

## Validate a setting

Add a check to the `validate()` of the class that owns the setting. Its message is shown to the administrator, so name the setting as it appears in the file:

```java
if (cooldownSeconds < 0) {
    throw new ConfigException("cooldown-seconds must not be negative");
}
```

### Refuse a value from a serializer

A setting read through a ConfigLib `Serializer` of your own (`@SerializeWith`, as `StorageSettings.DriverProperties` is) refuses a value by throwing `core.config.InvalidSettingException`. Its message is shown to the administrator as it is: name the setting and what it takes, and never quote the value. Any other exception from a serializer is reported as the setting having the wrong kind of value.

### What `validate()` cannot check

`validate()` runs without a server, in `PluginConfigTest` and when the plugin loads its file, so it can check numbers, text and shapes, but not what needs the server's registries: `Material.matchMaterial` or the existence of a sound or an enchantment. Check those in the module's `enable()` and `reload()` instead, and throw: a module that fails to enable stays off and says why, and a failed reload keeps the previous state (see "Reporting failures" in [Modules](Modules)).

## What administrators can expect

- The file is only written after the new content has been read and validated, and only when it differs. An invalid file is left exactly as it was, and the previous configuration stays active.
- An error names the setting and what it takes, such as `config.yml is invalid: storage.mysql.port must be a whole number`, or says what is wrong in the YAML and where: `config.yml is not valid YAML (a key appears twice, line 6, column 3)`. It never quotes a value, which may be a password: the messages are written by the plugin, not taken from ConfigLib or SnakeYAML, whose texts repeat the values.
- Their values are kept; comments they add and settings the plugin does not know are removed, with a warning for each unknown setting.
- A decimal for a whole-number setting (`refresh-ticks: 1.5`) is refused rather than cut to `1`; a setting read by a serializer of its own decides for itself. A file not saved as UTF-8 is refused with a message that says so.
- An empty file gets the defaults.
- On/off settings are written `true` or `false` (YAML 1.2).
- When the plugin rewrites the file, it keeps its POSIX permissions, owner and group. The temporary file it writes first, and the `.bak` of a migration, are created readable by the server's user only, and get the original's group, owner and permissions once the text is in them.
- A `config.yml` that is a symbolic link is written through to its target, which stays a link. A target the server cannot reach (a folder it may not enter, a loop of links) fails the start, and a reload keeps the running settings. A link whose target does not exist yet counts as a fresh install, written through the link.
- A valid file the server cannot write (a read-only file or folder) does not stop the plugin: the settings are loaded, and a warning says the file was not brought up to date.
- A message about a file that cannot be read or written names the file and gives a short reason, such as `config.yml could not be read or written (permission denied)`, never an absolute path. The same goes for `messages.yml`.

## Rename or move a setting

A new setting needs nothing more than a field. Renaming or moving one needs a migration step in `PluginConfig.MIGRATIONS`, so that the administrator's value follows:

```java
static final List<Consumer<Map<String, Object>>> MIGRATIONS = List.of(
        yaml -> ConfigMigrator.rename(yaml, "cooldown", "limits.cooldown-seconds"));
```

The step at index `i` upgrades a file from version `i + 1`, and `PluginConfig.VERSION` follows the number of steps by itself. Before migrating, the plugin keeps a copy of the file as `config.yml.v<n>.bak`.

## One YAML dialect

Files the plugin owns are read with ConfigLib or `core.yaml.Yaml`, both YAML 1.2. Do not use Bukkit's `YamlConfiguration` on them: it speaks YAML 1.1, where `no` or `12:30` are not strings, and would change the type of an administrator's values.

`Yaml.parse` refuses a file that would hang the server or exhaust its memory, each with a plain message that gives the line where it can: more than 64 nested levels, an alias (`*`) inside the anchor (`&`) it names, more than 100,000 values once aliases are expanded, more than 50 aliases of sections or lists, more than 3 MB of text, and a second document (a line `---`). `config.yml` and `messages.yml` both go through it.
