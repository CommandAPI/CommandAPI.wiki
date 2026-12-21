## Good to know

1. When publishing to GitHub, Modrinth, or Hangar, the file `changelog.md` is read and serves as the source for the changelog that will appear on the respective platform.
2. **Setting the list of supported versions:**
    - There's probably a better way to do this but for now it is what it is
    - Configuring the list of supported versions happens in the root `build.gradle.kts` for the Hangar publication task
    - Configuring the list of supported versions happens in the `build.gradle.kts` files of the Paper, Spigot, and Velocity plugin modules

## Publishing to GitHub

It is required to create an access token to publish a release to GitHub: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token

The fine-grained token must have the following permission set:

- "Contents" repository permissions (write)

The Gradle plugin will try to read this token from the `GITHUB_TOKEN` environment variable.

Once the token is set up, publishing is as easy as running `./gradlew publishToGitHub`

## Publishing to Modrinth

It is required to create a personal access token: https://modrinth.com/settings/account

It at least needs the `CREATE_VERSION` permission to run the `modrinth` task,  and optionally the `PROJECT_WRITE` permission to run the `modrinthSyncBody` task. I, however, don't think there's a need to run the `modrinthSyncBody` task.

The Gradle plugin is configured to read this token from the `MODRINTH_TOKEN` environment variable.

Once the token is configured, publishing works by running `./gradlew modrinth -Ppublish-modrinth=true --no-configuration-cache`. If `-Ppublish-modrinth=false` is used or if the option is omitted, the plugin runs in debug mode and will not publish anything.

## Publishing to Hangar

First, create a Hangar API token as desribed here: https://docs.papermc.io/misc/hangar-publishing/#adding-the-hangar_api_token-repository-secret

The Gradle plugin is configured to read this token from the `HANGAR_API_KEY` environment variable.

Once the token is configured, publishing works by running `./gradlew publishPluginPublicationToHangar`