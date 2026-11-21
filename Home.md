# Foliate

Foliate is a template for Minecraft plugins that run on [Folia](https://github.com/PaperMC/Folia). It targets Minecraft 26.2 and Java 25, and the same jar runs on Paper. These pages describe what the template provides and how to use it; for how Folia itself works, see the official [Folia overview](https://docs.papermc.io/folia/reference/overview/) and, in these pages, [Folia for Bukkit developers](Folia-for-Bukkit-developers).

Everything under `modules/` and `hooks/` is example code you can delete: the minimum is `core/`, the plugin class and one command. `contracts/` is empty, apart from its `package-info.java`: it is where your features will put what they offer each other (see [Architecture](Architecture)). [Making it yours](Making-it-yours) says how.

## I want to…

| I want to | Read |
| --- | --- |
| build it and see it run | [Getting started](Getting-started) |
| understand what is different on Folia, and the rules not to break | [Folia for Bukkit developers](Folia-for-Bukkit-developers) |
| turn the template into my own plugin | [Making it yours](Making-it-yours) |
| add a command, with arguments and permissions | [Commands](Commands) |
| react to something a player does | [Events](Events) |
| do something after a delay, or every few seconds for every player | [Scheduling](Scheduling) |
| let an administrator change a setting | [Configuration](Configuration) |
| say something to players, in a text an administrator can change or translate | [Messages](Messages) |
| keep data per player, or in a database | [Storage and player data](Storage-and-player-data) |
| try the plugin by hand, attach a debugger, read an error | [Debugging](Debugging) |
| test my code, and check it on a real server | [Testing](Testing) |
| remove a feature I do not need | [Making it yours](Making-it-yours) |
| publish a version | [Releasing](Releasing) |
| move to another Minecraft version | [Making it yours](Making-it-yours) |

## How the code is organised

[Architecture](Architecture) has the layout and the rules behind it. The features:

| Feature | Page |
| --- | --- |
| Modules, with a lifecycle | [Modules](Modules) |
| PlaceholderAPI | [Placeholders](Placeholders) |
| zMenu | [Menus](Menus) |
| The scoreboard on the side of the screen | [Scoreboard](Scoreboard) |
| Hooking into another plugin | [Optional integrations](Optional-integrations) |

## What is verified

CI runs the plugin's unit tests, a smoke test on a real Folia 26.2 server, and jobs that join that server with a real client and check the storage on MySQL and MariaDB. What each one covers, and what none of them can see, is in [Testing](Testing).
