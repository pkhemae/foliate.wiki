# Making it yours

## Rename the template

```bash
./gradlew renameTemplate -PnewName=Skylands -PnewGroup=com.example.skylands -PnewRepository=you/skylands
```

| Input | Becomes |
| --- | --- |
| `newName` | the plugin name, the class names (`SkylandsPlugin`), the command (`/skylands`), the permission nodes, the placeholder identifier, the table names |
| `newGroup` | the base package and its source folders |
| `newRepository` | the GitHub repository the website and the update check point to |

It checks its inputs before touching anything, refuses to run with uncommitted changes, and removes itself from the build when done. Run it once, on a clean checkout, before writing any code of your own, then run `./gradlew build`. Should a rename go wrong, `git checkout . && git clean -fd` brings the tree back.

### What it leaves to you

- the description in `gradle.properties`, and the authors in `build.gradle.kts` and the copyright holder in `LICENSE`, which the task turns into "Skylands contributors";
- the links in `README.md` and `CONTRIBUTING.md`, which now point to a wiki and an issue of your repository that do not exist yet;
- `FoliatePlugin.BSTATS_PLUGIN_ID`, your id on bStats;
- the table names, now `skylands_profiles` and `skylands_schema_history`: change them before your first release if you want others, because a migration that has shipped cannot be edited;
- the logo, `assets/logo.svg`, which shows the Folia project's icon: replace it with your own, since it is not yours to use as your plugin's identity;
- the README.

## Remove a feature you do not need

A feature is its package, the tests of that package, and what refers to it.

| Feature | Also remove |
| --- | --- |
| `metrics` | its line in `FoliatePlugin`; the `metrics` setting of `PluginConfig`; the `bstats` dependency |
| `update` | its line in `FoliatePlugin`; the `updateCheck` setting of `PluginConfig`; `updates` in `expectedModules` |
| `sidebar` | its line in `FoliatePlugin`; the `sidebar` section of `PluginConfig`; the `fastboard` dependency; `sidebar` in `expectedModules` |
| `profile` | its line in `FoliatePlugin`; `profiles` in `expectedModules`. Keep or replace the `V1` migration script: the database tests use its table |
| `core/storage` (with `profile`) | the `Database` lines in `FoliatePlugin` and in `SelfTest`; the `storage` section of `PluginConfig`; the `hikaricp` and `sqlite-jdbc` dependencies; `storage` in `expectedModules` |
| `hook/placeholderapi` | its line in `FoliatePlugin`; `PlaceholderAPI` in `softDepend`; its dependencies, its repository and its entry in `testServerPlugins`; `placeholderapi` in `expectedModules` |
| `hook/zmenu` | its line in `FoliatePlugin`; `MenuCommand`, its block in `FoliatePlugin` and its uses in `RootCommandTest`; `COMMAND_MENU` in `Permissions` and its node in `build.gradle.kts`; the `menu` messages in `lang/*.yml`; `core/menu`; `zMenu` in `softDepend`; its dependencies, repository and `testServerPlugins` entry; `inventories/`; `zmenu` in `expectedModules` |

`expectedModules`, in `build.gradle.kts`, is the list of modules the smoke test insists on finding enabled. Leaving a removed module in it makes the smoke test fail, which is the reminder.

## Target another Minecraft version

The target is set in `gradle/libs.versions.toml`. Bump `minecraft`, `folia-api` and the MockBukkit artifact together: they are tied to the Minecraft version. Two other places name the Minecraft line: `allowedVersions` in `renovate.json`, which keeps Renovate on it, and the badge in `README.md`.
