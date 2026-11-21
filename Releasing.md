# Releasing

## Publish a version

On a commit of `main` whose CI is green, push a tag named after the version, with a leading `v`:

```bash
git tag v1.2.0
git push origin v1.2.0
```

The release workflow (`.github/workflows/release.yml`) then runs two jobs. The first, `build`, has a token that can only read the repository:

1. it refuses a tag that is not a version (`v1.2.0`, `v1.2.0-rc.1`) or is not on `main`;
2. builds the plugin as that version and runs the tests;
3. runs the Folia smoke test, on the server test jar: the jar it is about to release, entry for entry, plus the server test (see [Testing](Testing#where-it-lives));
4. sets the plugin jar from `build/libs/` aside (the one without `-plain`, and never the server test jar, which stays in `build/server-test/`) and hands it to the next job as an artifact.

The second, `publish`, is the only one that can write to the repository. It runs no build tool and does not check out the code: Gradle, its plugins and the test server never run next to that token. It downloads the jar, writes its SHA-256 checksum next to it as `<jar>.sha256`, and publishes a GitHub release with both files and generated notes. A user checks a download with `sha256sum -c <jar>.sha256`.

A tag with a suffix, such as `v1.2.0-rc.1`, is published as a pre-release. If a release already exists for the tag (an earlier attempt, or one drafted by hand), its files are replaced. "Re-run failed jobs" on a failed `publish` reuses the jar `build` made, which is kept 7 days; after that, "Re-run all jobs" builds it again.

Before tagging, move the entries under "Unreleased" in `CHANGELOG.md` to a section for the new version, and add the database snapshot of the version, at the commit you tag: `src/test/resources/upgrade/README.md` gives the steps (write it with `UpgradeSnapshotWriter`, dump it with `sqlite3`, add its expected rows to `DatabaseUpgradeTest`), and [Storage and player data](Storage-and-player-data#databases-of-earlier-versions) says why. `gradle.properties` keeps the next snapshot version: bump it after a release.

What it needs from your repository: GitHub Actions enabled, and permission for the workflow to write to the repository's contents (the `publish` job declares `contents: write` itself, which an organisation policy can restrict).

**The smoke test runs under the Minecraft EULA.** Step 3 starts a real server with `-PacceptEula=true`, which accepts the [Minecraft EULA](https://aka.ms/MinecraftEULA) on the runner on your behalf. The CI workflow does the same for its smoke tests. If you do not agree to it, remove those steps (and the connected-client job, which also downloads Minecraft) from `.github/workflows/`.

## What CI runs

`.github/workflows/build.yml`, on every pull request and push to `main`:

| Job | What it checks | Keep it if |
| --- | --- | --- |
| `build` | `./gradlew build`: compile, unit tests, the shaded jar, and the server test jar (so a server test that no longer compiles fails here) | always |
| Folia smoke test | the plugin tests itself on a real Folia server, with and without the optional plugins (a `hooks` matrix) | always; drop the `hooks` matrix if you removed both hooks |
| Folia test with a connected client | a headless Minecraft client joins: what needs a player (see [Testing](Testing)); it has a `hooks` matrix too, and a variant that types the menu command | you want it. Without a menu command only the typed variant goes; without the hooks, drop the matrix. With everything removed it only checks that a player can join, stay connected and come back |
| Storage on MySQL and MariaDB | the profile storage on real servers | you kept `modules/profile` and `core/storage`, and want MySQL and MariaDB checked |
| Rename the template | that the template can still be renamed, with the configuration cache on, and that a name it must refuse is refused without touching the tree | never, in a plugin made from it: it skips itself, and you can delete it |

After removing a feature, remove the jobs that test it; a job that tests a deleted class fails. [Making it yours](Making-it-yours) lists them per feature.

## Licences of the bundled libraries

The plugin jar bundles FastBoard, ConfigLib, HikariCP and SnakeYAML Engine, and their licences ask for their notices to travel with them. `THIRD-PARTY-NOTICES`, at the root of the repository, lists each one with its licence and copyright, and `shadowJar` puts it in the jar as `META-INF/THIRD-PARTY-NOTICES`. A library you add to the bundle gets an entry there; one you remove loses it.

## Outbound connections

Hangar and Modrinth require a plugin to say what it connects to, and your users want to know. The template connects to nothing of its own, and to the database server the administrator configures when it uses MySQL or MariaDB. If you removed the database, the honest statement is that the plugin connects to nothing: say that. Anything you add that connects out (an update check, usage statistics) belongs on your download page.

Paper itself reports to bStats; you will see a `bStats` folder in `run/` after starting a server. That is the server's own setting, not your plugin's.

## Dependency updates

`renovate.json` configures [Renovate](https://docs.renovatebot.com/), once its GitHub app is installed on the repository. It keeps the Folia API on the Minecraft line you target: moving to another line is a change you make by hand, see "Target another Minecraft version" in [Making it yours](Making-it-yours). `renovate.json` itself names the line in `allowedVersions`: change it there too, and remove the rules for dependencies you removed.
