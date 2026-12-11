# VOID Menu

Fabric client mod for Minecraft 1.21.11. Mod id `voidmenu`, package `dev.voidmenu`.

Pinned toolchain: Fabric Loader 0.18.4, Fabric API 0.141.3+1.21.11, Loom 1.14-SNAPSHOT, Gradle 9.2.1, Java 21, Mojang official mappings.

Built automatically by GitHub Actions (`.github/workflows/build.yml`). The finished jar appears under the Actions tab as the `voidmenu-jar` artifact.

## Added automation modules

- **Auto Totem** is registered in the menu and remains restricted to a private single-player world that is not opened to LAN.
- **Auto Pot** is registered in the menu and uses the configured hotbar potion slot when health reaches its threshold. It requires single-player or explicit server permission through the existing `ServerGate`.
- **Auto Crit** is registered in the menu and calculates jump/fall timing while the attack key is held.

## Build the installable JAR

Push this project to GitHub, then open **Actions** and run **Build VOID Menu Fabric Mod**. Download the `voidmenu-fabric-mod` artifact from the completed workflow. Place the resulting JAR in the `mods` folder of the matching Minecraft 1.21.11 Fabric installation.
