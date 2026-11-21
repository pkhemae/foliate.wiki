# Messages

Every text shown to a player lives in `lang/<locale>.yml`, written in [MiniMessage](https://docs.papermc.io/adventure/minimessage/format/), and is shown in the language of whoever receives it.

## Add a message

In `src/main/resources/lang/en.yml` (and the other languages):

```yaml
cooldown:
  wait: "<prefix><red>Wait <white><seconds></white> more seconds."
```

Then:

```java
messages.send(player, "cooldown.wait", Placeholder.unparsed("seconds", String.valueOf(left)));
```

| Method | Shows the message as |
| --- | --- |
| `send` | chat |
| `sendActionBar` | the line above the hotbar |
| `showTitle` | a title and subtitle |
| `render` | nothing: returns the component |
| `renderLines` | nothing: returns one component per line of a list message |

A message written as a YAML list has one line per entry. A message set to `""` is not sent, which lets an administrator turn it off.

## Never parse what a player typed

Pass anything that comes from a player with `Placeholder.unparsed` or `Placeholder.component`. `Placeholder.parsed` would let them inject formatting and click events.

## Which language is used

For a key, in order: the viewer's locale (`fr_CA`), its language (`fr`), the `default-locale` of `config.yml`, then the English text built into the jar. Within a language, a key missing from the file on disk falls back to the built-in text, so new messages work after an update without anyone editing a file.

## The language files belong to the administrator

- The built-in files are copied once, on first start.
- Adding `lang/de.yml` adds German. Deleting a file removes that language. The `default-locale` must be a language with a file in the folder, or one built into the jar: deleting the file of a built-in language brings its built-in text back, with a warning in the console.
- A file whose name is not a locale (`backup.yml`), or a folder named like a language file, is ignored with a warning.
- Two files for one language (`fr_CA.yml` and `fr-CA.yml`): the first in name order that can be read is used, and the other is ignored with a warning.
- A file that cannot be read is handled like a broken one, below.
- A broken file refuses a reload and keeps the previous messages. At startup, the built-in text of its language stands in for it until it is fixed, with an error in the console; a broken file of a language that is not built in is skipped. If `default-locale` names a language with neither a usable file nor built-in text, the plugin does not start.

## Shared tags

`<prefix>` is available in every message. A hook can add its own with `messages.addSharedResolver(...)`, as the PlaceholderAPI hook does for `<papi:...>`. Arguments passed when sending a message take precedence over shared tags of the same name.

## MiniMessage outside the language files

`messages.parse(viewer, text, arguments...)` renders MiniMessage that comes from elsewhere, such as a line of `config.yml`, with the same shared tags.
