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

`MessageKeysTest` reads `src/main/java` and fails when a key passed as a string literal to `send`, `sendActionBar`, `render`, `renderLines` or `showTitle` is missing from `en.yml`. A key held in a variable is not checked.

`send` to an audience of several players renders the message for each of them on the calling thread, one after the other: a shared tag such as `<papi:...>` is then evaluated on that thread for players whose region it does not own. To send such a message to a group, send it to each player from that player's own scheduler.

## Never parse what a player typed

Pass anything that comes from a player with `Placeholder.unparsed` or `Placeholder.component`. `Placeholder.parsed` would let them inject formatting and click events.

## Which language is used

For a key, in order: the viewer's locale (`fr_CA`), its language (`fr`), the `default-locale` of `config.yml`, then the English text built into the jar. Within a language, a key missing from the file on disk falls back to the built-in text, so new messages work after an update without anyone editing a file.

## Built-in languages

The languages built into the jar are a constructor parameter of `MessageService`. `FoliatePlugin` passes `List.of("en", "fr")`, one entry per file in `src/main/resources/lang/`:

```java
MessageService messages = new MessageService(
        getDataPath(), List.of("en", "fr"), this::getResource, () -> config.get().defaultLocale(), getSLF4JLogger());
```

English must be in the list, since it is the last resort for every message: the constructor refuses a list without `en`. A name in the list whose file is missing from the jar is an error. To ship another language, add its file and its name; to drop one, see "A language" in [Making it yours](Making-it-yours).

## The language files belong to the administrator

- Each built-in file is copied once: on first start, or with the update that brings it. `lang/.built-in` lists what was copied, so a file you delete is not copied again; remove its line there to get it back. A folder the server cannot write to is left as it is, with a warning.
- Adding `lang/de.yml` adds German. Deleting a file removes that language.
- `default-locale` falls back to its language like a player's locale: `en_US` uses `en.yml`. A built-in language whose file was deleted uses its built-in text, with a warning. A `default-locale` with no text at all is an error: at startup English stands in until it is fixed, and a reload with it is refused.
- A file that is not saved as UTF-8 says so, and is handled like a broken one.
- A file whose name is not a locale (`backup.yml`), or a folder named like a language file, is ignored with a warning.
- Two files for one language (`fr_CA.yml` and `fr-CA.yml`): the first in name order that can be read is used, and the other is ignored with a warning.
- A file that cannot be read is handled like a broken one, below.
- A broken file refuses a reload and keeps the previous messages. At startup, the built-in text of its language stands in for it until it is fixed, with an error in the console; a broken file of a language that is not built in is skipped.

## Shared tags

A hook can add a tag to every message with `messages.addSharedResolver(...)`, as the PlaceholderAPI hook does for `<papi:...>`. Arguments passed when sending a message take precedence over shared tags of the same name.

## The prefix

`<prefix>` (or `<prefix/>`, in any case) is not a tag: before a message is parsed, it is replaced by the `prefix` text of the viewer's language, as if the administrator had written it there. So:

- A colour the prefix leaves open carries on into the message: with `prefix: "<gray>[P] <yellow>"`, the message is yellow.
- The prefix sees the shared tags and the message's arguments.
- The replacement is done once, and does not look at what it inserts: a `<prefix>` inside the prefix, or in a value passed with `Placeholder.parsed`, shows as text. `\<prefix>` stays text too.
- One limitation: the tag is also replaced inside a quoted tag argument (`<hover:show_text:'<prefix>'>`), where a prefix that holds the same quote would end the argument early.

## MiniMessage outside the language files

`messages.parse(viewer, text, arguments...)` renders MiniMessage that comes from elsewhere, such as a line of `config.yml`, with the same shared tags.
