# Foliate

Foliate is a template for Minecraft plugins that run on [Folia](https://github.com/PaperMC/Folia). It targets Minecraft 26.2 and Java 25, and the same jar runs on Paper. These pages describe what the template provides and how to use it; for how Folia itself works, see the official [Folia overview](https://docs.papermc.io/folia/reference/overview/).

## Start here

1. [Getting started](Getting-started): build it, run it on a test server.
2. [Scheduling](Scheduling): how to run work on the right thread.
3. [Architecture](Architecture): how the code is organised, and the rules behind it.
4. [Making it yours](Making-it-yours): rename the template and remove what you do not need.

## Guides

| Topic | Page |
| --- | --- |
| Features with a lifecycle | [Modules](Modules) |
| `config.yml` | [Configuration](Configuration) |
| Text shown to players | [Messages](Messages) |
| `/foliate` and its subcommands | [Commands](Commands) |
| PlaceholderAPI | [Placeholders](Placeholders) |
| zMenu | [Menus](Menus) |
| The scoreboard on the side of the screen | [Scoreboard](Scoreboard) |
| Database and per-player data | [Storage and player data](Storage-and-player-data) |
| Hooking into another plugin | [Optional integrations](Optional-integrations) |
| Unit tests and the Folia smoke test | [Testing](Testing) |
| Publishing a version | [Releasing](Releasing) |

## What has not been verified

CI runs the smoke test on a real Folia 26.2 server, with and without the optional plugins; it was also run by hand on Paper 26.2. Other CI jobs join that server with a real client, run headlessly, twice as the same player and in two languages: the scoreboard is created and refreshed without error, the profile is loaded, saved and counted again, the example menu opens, messages come in the player's language, the connection holds, and nothing is kept once the player is kicked; one variant has a Fabric client type the menu command. The profile storage runs in CI on MySQL and MariaDB too, not only SQLite. What the screen shows and clicks in a menu are not checked ([#56](https://github.com/pkhemae/foliate/issues/56)).
