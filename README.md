# minemods

RPG Core is a server-side Fabric mod for Minecraft Java 1.21.11. Its source
project is in [`rpgcore.zip`](rpgcore.zip).

## Build

Use JDK 21, extract `rpgcore.zip`, then run `./gradlew build` from the
`rpgcore` directory (Windows: `gradlew.bat build`). The JAR is created in
`build/libs/`.

## Publish a release

After merging changes, push a version tag such as `v1.0.1` to build the mod
and attach the JAR to a GitHub Release:

```sh
git tag v1.0.1
git push origin v1.0.1
```

The tag version is used as the mod version. Install the released JAR on a
Fabric server with Fabric API.