# Foliate

Foliate is a starting point for Minecraft plugins that run on [Folia](https://github.com/PaperMC/Folia), the fork of Paper where regions of the world tick in parallel. It targets Minecraft 26.2 and Java 25, and the same jar runs on Paper.

Folia has no main thread, which breaks most of what plugin developers take for granted. Foliate gives you the parts every plugin needs, already written the way Folia requires.

## Start here

1. [Getting started](Getting-started): build it, run it on a test server.
2. [Folia threading](Folia-threading): the three rules everything else follows from.
3. [Making it yours](Making-it-yours): rename the template and remove what you do not need.

## Guides

| Topic | Page |
| --- | --- |
| Features with a lifecycle | [Modules](Modules) |
| `config.yml` | [Configuration](Configuration) |
| Text shown to players | [Messages](Messages) |
| `/foliate` and its subcommands | [Commands](Commands) |
| PlaceholderAPI | [Placeholders](Placeholders) |
| zMenu | [Menus](Menus) |
| The scoreboard on the side of the screen | [Scoreboard sidebar](Scoreboard-sidebar) |
| Database and per-player data | [Storage and player data](Storage-and-player-data) |
| Hooking into another plugin | [Optional integrations](Optional-integrations) |
| Unit tests and the Folia smoke test | [Testing](Testing) |
| Publishing a version | [Releasing](Releasing) |

## What has not been verified

CI runs the smoke test on a real Folia 26.2 server, with and without the optional plugins; it was also run by hand on Paper 26.2. Nothing so far has connected a player, so these rest on unit tests only: the sidebar actually drawing (FastBoard does not officially support Folia), a menu opening, the login and quit flow of the player data, and messages shown in a player's own language. MySQL and MariaDB were not exercised either, only SQLite.
