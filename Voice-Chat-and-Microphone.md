# Voice Chat and Microphone

Minecraft itself doesn't use a microphone, but voice chat mods such as [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) do. For privacy, the snap isn't allowed to use the microphone until you say so.

## Turn the microphone on

**In Settings:** open **Settings › Apps › Minecraft** and switch on **Record audio**. If it asks for your password, enter it.

![Settings › Apps › Minecraft, with the Record audio switch](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-installer/images/settings-apps-record-audio.png)

**Or in a terminal**, once:

```
sudo snap connect mc-installer:audio-record
```

Either way, restart Minecraft afterwards.

## Turn it off again

Switch **Record audio** off in the same place, or run:

```
sudo snap disconnect mc-installer:audio-record
```

## Voice chat mods

Voice chat mods are Fabric (or Forge) mods: set up Fabric first, see [[Mods]]. The server you play on needs the same voice chat mod.
