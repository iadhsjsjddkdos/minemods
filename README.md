# minemods

RPG Core is a server-side Fabric mod for Minecraft Java 1.21.11. Its source
project is in [`rpgcore.zip`](rpgcore.zip).

## Build

Use JDK 21, extract `rpgcore.zip`, then run `./gradlew build` from the
`rpgcore` directory (Windows: `gradlew.bat build`). The JAR is created in
`build/libs/`.

## Publish a release

After merging changes, open **Actions > Build and release RPG Core > Run
workflow**. The release tag and mod version default to `1.1v`; run the
workflow to build the JAR and create or update that GitHub Release. Change the
tag input to a value like `1.2v` for a new release version. Re-running an
existing tag replaces its JAR asset.

Install the released JAR on a Fabric server with Fabric API.