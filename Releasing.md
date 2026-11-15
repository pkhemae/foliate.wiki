# Releasing

On a commit of `main` whose CI is green, push a tag named after the version, with a leading `v`:

```bash
git tag v1.2.0
git push origin v1.2.0
```

The release workflow then:

1. refuses a tag that is not a version (`v1.2.0`, `v1.2.0-rc.1`) or is not on `main`;
2. builds the plugin as that version and runs the tests;
3. runs the Folia smoke test;
4. publishes a GitHub release with the jar attached and generated notes.

A tag with a suffix, such as `v1.2.0-rc.1`, is published as a pre-release.

Before tagging, move the entries under "Unreleased" in `CHANGELOG.md` to a section for the new version. `gradle.properties` keeps the next snapshot version: bump it after a release.

## The update check

Installed copies ask GitHub once at startup for the latest release of the repository and say so in the console when it is newer. Pre-releases are never announced. Administrators can turn it off with `update-check: false`.

## Outbound connections

Hangar and Modrinth require a plugin to say what it connects to. Tell your users about these on your download page:

| Connection | Setting | What is sent |
| --- | --- | --- |
| Update check, to the GitHub API at startup | `update-check` | nothing beyond what any request reveals: the server's address and Java's user agent |
| Metrics, to bStats.org | `metrics` | a random server id, player count, online mode, server, plugin and Java versions, operating system, processor cores |

Metrics stay off until you register your plugin on [bStats](https://bstats.org) and put its id in `FoliatePlugin.BSTATS_PLUGIN_ID`. Both settings are read at startup. With MySQL or MariaDB the plugin also connects to the database server the administrator configured.

## Dependency updates

`renovate.json` configures [Renovate](https://docs.renovatebot.com/), once its GitHub app is installed on the repository. It keeps the Folia API on the Minecraft line you target: moving to another line is a change you make by hand, in `gradle/libs.versions.toml`, where everything tied to the Minecraft version is marked. `renovate.json` itself names the line in `allowedVersions`: change it there too.
