# Configuration

`config.yml` is described by one class, `PluginConfig`. The file is generated from it, comments included, so the class is the single place to edit.

## Add a setting

```java
@Comment("Seconds a player must wait between two uses.")
private int cooldownSeconds = 30;

public int cooldownSeconds() {
    return cooldownSeconds;
}
```

On the next start, every server's `config.yml` gains `cooldown-seconds: 30` with its comment. Group related settings in a nested class annotated with `@Configuration`, as `Sidebar` and `Storage` are.

Fields cannot be `final` (the library sets them by reflection), so there are no setters: a configuration is never modified after it is loaded. A getter of a collection must return a copy (`List.copyOf`).

## Read a setting

```java
int seconds = config.get().cooldownSeconds();
```

Call `config.get()` each time you need a value rather than keeping the result in a field: that is what makes `/foliate reload` take effect. It is safe from any thread.

## Validate a setting

Add a check to `validate()`. Its message is shown to the administrator, so name the setting as it appears in the file:

```java
if (cooldownSeconds < 0) {
    throw new ConfigException("cooldown-seconds must not be negative");
}
```

## What administrators can expect

- The file is only written after the new content has been read and validated, and only when it differs. An invalid file is left exactly as it was, and the previous configuration stays active.
- Their values are kept; comments they add and settings the plugin does not know are removed, with a warning for each unknown setting.
- An empty file gets the defaults.
- On/off settings are written `true` or `false` (YAML 1.2).

## Rename or move a setting

A new setting needs nothing more than a field. Renaming or moving one needs a migration step in `ConfigMigrator`, so that the administrator's value follows:

```java
private static final List<Consumer<Map<String, Object>>> STEPS = List.of(
        yaml -> rename(yaml, "cooldown", "limits.cooldown-seconds"));
```

The step at index `i` upgrades a file from version `i + 1`. Before migrating, the plugin keeps a copy of the file as `config.yml.v<n>.bak`.

## One YAML dialect

Files the plugin owns are read with ConfigLib or `core.yaml.Yaml`, both YAML 1.2. Do not use Bukkit's `YamlConfiguration` on them: it speaks YAML 1.1, where `no` or `12:30` are not strings, and would change the type of an administrator's values.
