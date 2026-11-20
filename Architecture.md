# Architecture

The code is organised in layers with one rule: a part may depend on the part below it, never on its neighbours.

```
FoliatePlugin, PluginConfig          know everything: they compose the plugin
        │
        ▼
modules/   hooks/   commands/   selftest/        depend on core only, never on each other
        │
        ▼
core/                                knows nothing of the plugin
```

## What each part is

| Part | What it holds | Can depend on |
| --- | --- | --- |
| `core/` | Reusable infrastructure: scheduling, the module lifecycle, configuration loading, messages, the database, the machinery for per-player data, YAML, and the small interfaces that features expose to each other | itself |
| `modules/` | The plugin's features, one package each: `scoreboard`, `profile` | `core` and itself |
| `hooks/` | Integrations with other plugins, one package each: `placeholderapi`, `zmenu` | `core` and itself |
| `commands/` | `RootCommand` and one class per subcommand | `core` |
| `selftest/` | What the [smoke test](Testing) runs on a real server | `core` |
| `FoliatePlugin`, `PluginConfig` | The composition root: they create the parts and wire them together | everything |

## The rules

1. **`core` knows nothing of the plugin's features.** It never imports a module, a hook, a command or `PluginConfig`. A service of `core` that needs a setting, or a list of the plugin's data such as the database migrations, receives it from the caller.
2. **A feature never depends on another feature.** `modules/scoreboard` does not import `modules/profile`; if two features need to share something, it belongs in `core`. When a command or a feature needs only to *read* (or to change one value of) what another one keeps, `core` holds a narrow interface that the feature implements, such as `Menus` (implemented by the zMenu hook) or `ProfileLookup` (implemented by `ProfileModule`): the interface names no feature, and the one who needs it never imports the one who implements it.
3. **A module owns its settings.** Its settings class lives in its package and the module receives a supplier of it, so it never sees the rest of the configuration. See [Configuration](Configuration).
4. **Only the composition root wires things.** Dependencies are passed through constructors, in `FoliatePlugin#start`, which is the one place that shows what depends on what. There are no static singletons and no injection framework.

A feature is therefore a package plus one line in `FoliatePlugin` and one field in `PluginConfig`. Deleting it is described in [Making it yours](Making-it-yours); adding one in [Modules](Modules) and [Optional integrations](Optional-integrations).

## It is enforced

`ArchitectureTest` reads every mention of the plugin's packages in the source files (plain, wildcard and static imports, and qualified names) and fails, naming the file and the reference, when a part reaches for something it may not depend on. A rule that nobody checks erodes, so a change that breaks the layout does not pass the build.

## Why this shape

- A reader can tell from a package name whether it is infrastructure or a feature.
- Removing or replacing a feature does not touch `core`, and a bug in one feature cannot reach another.
- `core` can be read, tested and reused without knowing what this plugin does: its tests use settings classes of their own.
