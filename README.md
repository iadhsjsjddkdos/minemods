# minemods

RPG Core is a server-side Fabric mod for Minecraft Java 1.21.11. Its source
project is in [`rpgcore (1).zip`](rpgcore%20(1).zip).

## Build

Use JDK 21, extract `rpgcore (1).zip`, then run `./gradlew build` from the
`rpgcore` directory (Windows: `gradlew.bat build`). The JAR is created in
`build/libs/`.

## Publish a release

After merging changes, open **Actions > Build and release RPG Core > Run
workflow**. Leave the optional release tag blank to automatically increment
the latest release (for example, `1.2v` to `1.3v`), or enter a specific version.
The workflow builds the JAR and creates or updates that GitHub Release.
Re-running an existing tag replaces its JAR asset.

Install the released JAR on a Fabric server with Fabric API.