# Menus

Menus are rendered by [zMenu](https://github.com/Maxlego08/zMenu), an optional dependency: each menu is a YAML file that administrators can edit. Without zMenu the plugin runs without menus.

## Add a menu

1. Put its zMenu file in `src/main/resources/inventories/`, for example `shop.yml`. The format is described in the [zMenu documentation](https://docs.groupez.dev/zmenu/).
2. Add its name to `ZMenuHook.MENUS`:

   ```java
   private static final List<String> MENUS = List.of("example", "shop");
   ```

3. Open it:

   ```java
   menus.open(player, "shop");
   ```

`open` is safe from any thread: the menu is opened from the player's own region. The player is told when the menu does not exist or menus are unavailable.

## Without zMenu

Without zMenu, or when its hook failed to enable, no module offers `Menus`, and `/foliate menu`, which the hook offers itself (`MenuCommand`, in `hooks/zmenu/`), does not exist. A module that wants to open a menu asks the module manager for it, once the modules are enabled:

```java
modules.enabledOf(Menus.class).stream().findFirst().ifPresent(menus -> /* hand it to the module */);
```

The rest of the plugin only knows the `Menus` interface, in `contracts.menu`, never zMenu itself. `MenuException`, what the hook throws when the menus cannot be loaded, stays in the hook.

## For administrators

The default files are copied to `plugins/Foliate/inventories/` on first start. `/foliate reload` reloads them; when a file is invalid the reload is refused with zMenu's explanation and the previous menus stay in place.

## Forms and confirmations

For a simple form or a confirmation, Paper's native [Dialog API](https://docs.papermc.io/paper/dev/dialogs/) needs no plugin at all.
