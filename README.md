<p align="center"><img src="./.idea/icon.png" alt="Logo" width="200"></p>
<h1 align="center">Sable<br>
<div align="center">
   <a href="https://discord.gg/createaeronautics">
        <img alt="Discord" src="https://img.shields.io/discord/937435293294919690?style=flat&logo=discord&label=Discord&color=5865F2">
    </a>
    <a href="https://modrinth.com/mod/sable">
        <img src="https://img.shields.io/modrinth/dt/sable?logo=modrinth&amp;label=&amp;suffix=%20&amp;style=flat&amp;color=242629&amp;labelColor=5CA424&amp;logoColor=1C1C1C" alt="Modrinth Download"/>
    </a>
    <a href="https://www.curseforge.com/minecraft/mc-mods/sable">
        <img src="https://img.shields.io/curseforge/dt/1312371?logo=curseforge&amp;label=&amp;suffix=%20&amp;style=flat&amp;color=242629&amp;labelColor=F16436&amp;logoColor=1C1C1C" alt="CurseForge Download"/>
    </a>
</div>
</h1>

> This branch is an unofficial Android compatibility build based on Sable 2.0.6. Android ARM64 uses a Bionic-linked native and launcher-private extraction path; other platforms retain the original native selection and game-directory extraction behavior. It has not yet been verified on an Android device.

<p>Sable is an intrusive library mod for Minecraft that adds my take on interactive moving block structures, called "sub-levels". Sub-levels contain normal Minecraft chunks, entities, and block-entities, but exist at a separate dynamic position and orientation within Minecraft levels. My goal is to maximize compatibility, performance, and immersion of interacting with sub-levels, as simply as possible.</p>

### Compatibility Warning

Sable is an incredibly intrusive mod. It makes extensive use of mixins, and is prone to extensive compatibility issues
with other mods.

### Developers

For adding optional, and simple compatibility to a mod to function alongside Sable,
view [Sable Companion](https://github.com/ryanhcode/sable-companion).

View the [Sable Developer Wiki](https://github.com/ryanhcode/sable/wiki) for documentation and guides.

Join sable zone for development discussion: https://discord.gg/pnkzu2dtVA

# Building Rust Natives

1. Install Docker from https://www.docker.com/get-started/ or from your relevant package manager
2. Run `gradlew sable_rapier:buildImages` (only has to be done once)
3. Run `gradlew sable_rapier:buildRustNatives`

## Android (ARM64)

The Android native is built for Rust's `aarch64-linux-android` target and links against Android Bionic; it is deliberately separate from the glibc-linked Linux AArch64 native. On a Linux build host, install Android NDK 27.2.12479018, set `ANDROID_NDK_HOME` to that NDK directory, then build the native and NeoForge mod with:

```sh
ANDROID_NDK_HOME="$ANDROID_HOME/ndk/27.2.12479018" ./gradlew sable_rapier:buildImages sable_rapier:buildRustNatives
./gradlew :neoforge:build
```

Run the commands in order so the Android library is packaged before the mod JAR is built. The Gradle native task packages `sable_rapier_aarch64_android.so` alongside the desktop natives. At runtime, Android is detected from the Android environment/private temporary-directory properties. Sable extracts only its own Rapier library under `java.io.tmpdir/sable/natives`, which should be launcher app-private storage, rather than the shared `.minecraft` game directory. Desktop native extraction remains unchanged. Android support is currently limited to ARM64; runtime verification on Zalith is still required.

### Thanks

- Dimforge maintainers and contributors for their amazing work on the Rapier physics engine, included in the default
  physics pipeline
- Eriksonn for the sub-level splitting region algorithm, floating blocks, and amazing math wizardry
- Ocelot for the fancy sub-level renderer and an incredible amount of optimization and API help
- Cyvack for many Create compatibility fixes and features, assembly help, and general development
- BeeIsYou for lift math, compatibility fixes, bug-fixes, and lots of general development
- KyanBirb for assets, compatibility fixes, bug-fixes and lots of general development
- Cake for bug-fixes and general development help
- Rhyguy1 for morale

### Licensing

Unless otherwise stated, all content in this repository is licensed under [Polyform Shield License 1.0.0](LICENSE.md) by
RyanHCode.
