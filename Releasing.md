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

## Outbound connections

Hangar and Modrinth require a plugin to say what it connects to, and your users want to know. The template connects to nothing of its own: only the database server the administrator configures, when it uses MySQL or MariaDB. Anything you add that connects out (an update check, usage statistics) belongs on your download page.

## Dependency updates

`renovate.json` configures [Renovate](https://docs.renovatebot.com/), once its GitHub app is installed on the repository. It keeps the Folia API on the Minecraft line you target: moving to another line is a change you make by hand, in `gradle/libs.versions.toml`, where everything tied to the Minecraft version is marked. `renovate.json` itself names the line in `allowedVersions`: change it there too.
