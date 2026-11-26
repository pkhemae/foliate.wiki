# Optional integrations

An integration with another plugin is a **hook**: a module that only exists when the other plugin is installed, so the plugin runs the same without it. `PlaceholderApiHook` and `ZMenuHook` are the two examples.

## Add a hook

**1. Declare the dependency.** Add the API's version and coordinates to `gradle/libs.versions.toml`:

```toml
[versions]
luckperms = "5.5"

[libraries]
luckperms-api = { module = "net.luckperms:api", version.ref = "luckperms" }
```

Then, in `build.gradle.kts`, add the plugin to `softDepend` and its API as `compileOnly`. If the API is not on Maven Central, add its repository to the `repositories` block as well.

```kotlin
softDepend = listOf("PlaceholderAPI", "zMenu", "LuckPerms")
```

```kotlin
compileOnly(libs.luckperms.api)
```

**2. Write the hook** as a `Module` that implements only your own interfaces. It is the hook's entry point, `hooks/luckperms/LuckPermsHook.java`, alone in its package like every entry point: what it does with the other plugin goes in a concept beside it, as zMenu's menus are in `hooks/zmenu/menu/` (see [Laying out a feature](Architecture#laying-out-a-feature)):

```java
public final class LuckPermsHook implements Module {

    public static final String PLUGIN_NAME = "LuckPerms";

    @Override
    public String name() {
        return "luckperms";
    }

    @Override
    public void enable() {
        // use the other plugin's API here
    }
}
```

**3. Register it through `hook`** in `FoliatePlugin#start`:

```java
hook(modules, LuckPermsHook.PLUGIN_NAME, () -> new LuckPermsHook());
```

`hook` creates it only when the other plugin is enabled, and leaves it out, with an error in the log, if it does not link against the installed version.

## Why this shape

No class of the other plugin may be loaded when it is absent. Two things guarantee it:

- the hook is created inside the supplier, which only runs when the plugin is present;
- the hook class itself extends nothing from the other plugin. Classes that must, such as a PlaceholderAPI expansion (`FoliateExpansion`, in `hooks/placeholderapi/expansion/`), stay behind it and are only created in `enable()`.

Keep as little of the other plugin's state as you can: it can reload on its own. `Menus`, which holds the zMenu hook's menu logic, keeps no menu object, and looks the menu up in zMenu each time it opens one, so that `/zm reload inventory` cannot leave it holding a menu zMenu has deleted. When that lookup fails, the player is told menus are unavailable (`zmenu.unavailable`) instead of getting nothing.

## Let the rest of the plugin use it

When another feature needs it, give it an interface in `contracts` and have the hook implement it; the template has none, since its features need nothing from each other. The interface holds no code of the other plugin, so the rest of the plugin compiles and runs without it. For a `Ranks` interface that `LuckPermsHook` implements, `modules.enabledOf(Ranks.class)`, once the modules are enabled, gives the hook when LuckPerms is installed and the hook started, and an empty list otherwise. A subcommand of the integration lives in the hook's `command` package, and the hook offers it as a `SubcommandProvider`, as `ZMenuHook` does for `/foliate menu` (see [Commands](Commands)): it then exists only when the hook runs. It must not touch a class of the other plugin outside the hook's methods.

## On the test servers

To have the other plugin on `runFolia` and required by the smoke test, add it to `testServerPlugins` and `expectedModules` in `build.gradle.kts`.

## Libraries that are not plugins

A library you bundle goes in `implementation(...)`. It is shaded into the jar and relocated under your own package automatically, so it cannot clash with the copy another plugin ships. Give it an entry in `THIRD-PARTY-NOTICES` (its licence and copyright), which goes into the jar with it, and add its package to `BUNDLED_LIBRARIES` in `ArchitectureTest`: the server test's classes are not relocated, so the test keeps them from using it.
