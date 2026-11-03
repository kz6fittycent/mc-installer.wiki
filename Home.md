# Minecraft Installer

A snap that installs the official **Minecraft: Java Edition** launcher on Linux and keeps it up to date. Minecraft itself isn't included: the launcher downloads it when you sign in with your Microsoft account.

Install it with `sudo snap install mc-installer`, then open **Minecraft** from your app menu.

## Pages

- [[Mods]]: install Fabric and add mods, including for servers that need them

## Good to know

- Your game files are in `~/snap/mc-installer/current/.minecraft/` (worlds are in `saves`, screenshots in `screenshots`).
- **Voice chat mods** need the microphone, which isn't connected automatically. Run this once: `sudo snap connect mc-installer:audio-record`
- Found a problem? Open an [issue](https://github.com/kz6fittycent/mc-installer/issues).

If you like what I'm doing, please consider supporting me on [Patreon](https://www.patreon.com/kz6fittycent).

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
