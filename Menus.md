# Menus

Menus are rendered by [zMenu](https://github.com/Maxlego08/zMenu), an optional dependency: each menu is a YAML file that administrators can edit. Without zMenu the plugin runs without menus.

## Add a menu

1. Put its zMenu file in `src/main/resources/inventories/`, for example `shop.yml`. The format is described in the [zMenu documentation](https://docs.groupez.dev/zmenu/).
2. Add its name to `Menus.MENUS`, in `hooks/zmenu/menu/`:

   ```java
   private static final List<String> MENUS = List.of("example", "shop");
   ```

3. Open it with `Menus#open`, which `ZMenuHook` hands to what needs it (`MenuCommand` receives `menus::open`):

   ```java
   menus.open(player, "shop");
   ```

`open` is safe from any thread: the menu is opened from the player's own region. It looks the menu up in zMenu each time, by the plugin and the file name, and only for a name in `MENUS`. The player is told when the menu does not exist (`zmenu.unknown`), or when menus are unavailable (`zmenu.unavailable`): the hook is not running, or the lookup failed. zMenu keeps a plugin's menus in a plain list, which a reload on the global region can be changing while a player's region reads it; such a failure is logged at debug level only, and trying again works.

## Without zMenu

Without zMenu, or when its hook failed to enable, `/foliate menu`, which the hook offers itself (`MenuCommand`, in `hooks/zmenu/command/`), does not exist. Nothing outside the hook knows zMenu.

A module that needs to open menus must not import the hook (a feature never depends on another): give it a narrow interface in `contracts/menu/` that `ZMenuHook` implements (by passing the call on to `Menus`), and hand it the hook from `FoliatePlugin`, or ask the module manager once the modules are enabled (`modules.enabledOf(YourInterface.class)`). See [Architecture](Architecture). `MenuException`, what `Menus` throws when the menus cannot be loaded, stays in the hook, next to it in `hooks/zmenu/menu/`.

## For administrators

The default files are copied to `plugins/Foliate/inventories/` on first start. `/foliate reload` reloads them; when a file is invalid the reload is refused with zMenu's explanation and the previous menus stay in place.

zMenu's own `/zm reload inventory <name>` is safe too. It replaces the menu with a new object, and since the plugin keeps no menu object, the next `/foliate menu` opens the new one. A later `/foliate reload` replaces the menus zMenu holds for the plugin at that moment, so it leaves no duplicate behind.

## Forms and confirmations

For a simple form or a confirmation, Paper's native [Dialog API](https://docs.papermc.io/paper/dev/dialogs/) needs no plugin at all.
