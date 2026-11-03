# Voice Chat and Microphone

Minecraft itself doesn't use a microphone, but voice chat mods such as [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) do. For privacy, the snap isn't allowed to use the microphone until you say so.

## Turn the microphone on

In a terminal, once:

```
sudo snap connect mc-installer:audio-record
```

Or in **Settings > Apps > Minecraft**, switch on **Microphone**.

![Minecraft's permissions in Settings](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-installer/images/settings-app-permissions.png)

Restart Minecraft afterwards.

## Turn it off again

```
sudo snap disconnect mc-installer:audio-record
```

## Voice chat mods

Voice chat mods are Fabric (or Forge) mods: set up Fabric first, see [[Mods]]. The server you play on needs the same voice chat mod.
