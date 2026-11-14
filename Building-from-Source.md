# Building from Source

## Toolchain

| Component | Version |
|---|---|
| Minecraft / mappings | 1.12.2, MCP `snapshot_20170624` |
| LiteLoader | `1.12.2-SNAPSHOT` (repository `dl.liteloader.com/versions`) |
| JDK | **Java 8** |
| Gradle | 4.10.3, through the wrapper included in the repository |
| Build plugin | `com.anatawa12.forge:ForgeGradle:2.3-1.0.+` (LiteLoader flavour, `net.minecraftforge.gradle.liteloader`) |
| Tests | JUnit 4.12 |

Forge itself is not used; ForgeGradle is only the build tool that provides the Minecraft sources and mappings.

## Steps

```
git clone https://github.com/judamar/IsoRender.git
cd IsoRender
./gradlew setupDecompWorkspace   # once: downloads and deobfuscates Minecraft (takes a while)
./gradlew build                  # compiles, runs the tests, packages and validates
```

The result is **`build/libs/mod-isorender-1.0.0-mc1.12.2.litemod`**. Copy it to `<game directory>/mods/` of a Minecraft 1.12.2 profile with LiteLoader.

Other useful commands:

```
./gradlew test                                                   # only the unit tests
./gradlew test --tests com.judamar.isorender.SmokeTest           # a single test class
```

`build` also runs `validarLitemod`, which fails if the package lacks `litemod.json` or `LICENSE`, if the version in `litemod.json` differs from the project's, or if `mcversion` is not `1.12.2`.

## JDK 8

`gradle.properties` pins the JDK with `org.gradle.java.home=...` (a path to a JDK 8 installation) and disables the Gradle daemon. **Change that path to your own JDK 8.** The project compiles with Java 8 source and target compatibility.

## Known problem: `ZipException: invalid entry compressed size`

With a clean Gradle cache, `./gradlew setupDecompWorkspace` can fail with `ZipException: invalid entry compressed size` (seen with JDK 8u512). The workaround:

1. Re-pack every `*-sources.jar` under `~/.gradle/caches/modules-2/files-2.1` **without compression** (STORED).
2. Delete `~/.gradle/caches/minecraft/deobfedDeps/**/*sources*`.
3. Run `./gradlew setupDecompWorkspace` again.

## Versioning

The version appears in three places: `version` in `build.gradle`, `"version"` in `src/main/resources/litemod.json` and the literal returned by `LiteModIsoRender.getVersion()`. The `validarLitemod` task only compares the first two, so when you bump the version change all three. The `.litemod` name comes from the LiteLoader plugin (`mod-isorender-<version>-mc1.12.2.litemod`).

## Project layout

```
src/main/java/com/judamar/isorender/   code, by package (seleccion, render, menu, configuracion)
src/main/resources/litemod.json        descriptor (written by hand)
src/test/java/                         unit tests (pure logic only)
docs/                                  MANUAL.md and TECNICA.md (English); internal documents (Spanish)
LICENSE                                MIT; also packaged inside the .litemod
```

Read [[Technical Overview\|Technical-Overview]] before changing the render code. The mod must stay read-only with respect to the world, and any failure must be reported in the chat without closing the game.
