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

Without zMenu, or when its hook failed to enable, `/foliate menu`, which the hook offers itself (`MenuCommand`, in `hooks/zmenu/`), does not exist. Nothing outside the hook knows zMenu.

A module that needs to open menus must not import the hook (a feature never depends on another): give it a narrow interface in `contracts/menu/` that `ZMenuHook` implements, and hand it the hook from `FoliatePlugin`, or ask the module manager once the modules are enabled (`modules.enabledOf(YourInterface.class)`). See [Architecture](Architecture). `MenuException`, what the hook throws when the menus cannot be loaded, stays in the hook.

## For administrators

The default files are copied to `plugins/Foliate/inventories/` on first start. `/foliate reload` reloads them; when a file is invalid the reload is refused with zMenu's explanation and the previous menus stay in place.

## Forms and confirmations

For a simple form or a confirmation, Paper's native [Dialog API](https://docs.papermc.io/paper/dev/dialogs/) needs no plugin at all.
