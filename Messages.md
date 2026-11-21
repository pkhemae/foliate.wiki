# Messages

Every text shown to a player lives in one file, `messages.yml`, written in [MiniMessage](https://docs.papermc.io/adventure/minimessage/format/). The plugin speaks one language, the one of that file: it ships in English, and an administrator translates it by editing the file.

## Add a message

In `src/main/resources/messages.yml`:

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

`MessageKeysTest` reads `src/main/java` and fails when a key passed as a string literal to `send`, `sendActionBar`, `render`, `renderLines` or `showTitle` is missing from `messages.yml`. A key held in a variable is not checked.

`send` to an audience of several players renders the message for each of them on the calling thread, one after the other, since a shared tag can depend on who reads it: a tag such as `<papi:...>` is then evaluated on that thread for players whose region it does not own. To send such a message to a group, send it to each player from that player's own scheduler.

## Never parse what a player typed

Pass anything that comes from a player with `Placeholder.unparsed` or `Placeholder.component`. `Placeholder.parsed` would let them inject formatting and click events.

## The file belongs to the administrator

`MessageService` reads `messages.yml` in the plugin folder (`plugins/Foliate/messages.yml`):

- It is copied from the jar when it is missing: on the first start, or after the administrator deleted it, which is how to get the built-in text back. A folder the server cannot write to is left as it is, with a warning, and the built-in text is used.
- A key missing from it falls back to the text built into the jar, so the messages an update brings work without anyone editing the file. A key missing from both is shown as the key itself, with a warning in the console.
- A broken file, one that is not saved as UTF-8, or one that cannot be read refuses a reload and keeps the previous messages. At startup, the built-in text stands in for it until it is fixed and reloaded, with an error in the console.

## Translate the plugin

- **On a server**: edit `plugins/Foliate/messages.yml`, then `/foliate reload`. Keys left untranslated keep the built-in English text.
- **For every server**: translate `src/main/resources/messages.yml` itself. The plugin then ships in that language, and `MessageKeysTest` still checks the keys against it.

A player's game language plays no part: everyone reads the same text.

The constructor takes the plugin folder, a way to open a file of the jar, and a logger:

```java
MessageService messages = new MessageService(getDataPath(), this::getResource, getSLF4JLogger());
```

## Shared tags

A hook can add a tag to every message with `messages.addSharedResolver(...)`, as the PlaceholderAPI hook does for `<papi:...>`. Arguments passed when sending a message take precedence over shared tags of the same name.

## The prefix

`<prefix>` (or `<prefix/>`, in any case) is not a tag: before a message is parsed, it is replaced by the `prefix` text of `messages.yml`, as if the administrator had written it there. So:

- A colour the prefix leaves open carries on into the message: with `prefix: "<gray>[P] <yellow>"`, the message is yellow.
- The prefix sees the shared tags and the message's arguments.
- The replacement is done once, and does not look at what it inserts: a `<prefix>` inside the prefix, or in a value passed with `Placeholder.parsed`, shows as text. `\<prefix>` stays text too.
- One limitation: the tag is also replaced inside a quoted tag argument (`<hover:show_text:'<prefix>'>`), where a prefix that holds the same quote would end the argument early.

## MiniMessage outside messages.yml

`messages.parse(viewer, text, arguments...)` renders MiniMessage that comes from elsewhere, such as a line of `config.yml`, with the same shared tags. `messages.render(key, arguments...)` renders a message for no viewer in particular, such as a kick message written before the player exists (`PlayerStore` takes one); a shared tag that needs a viewer then has none.
