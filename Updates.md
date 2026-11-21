# Updates

Three things update, all by themselves:

| What | How it updates |
| --- | --- |
| **The snap** (this installer, and the MC Mods app) | Snaps update automatically in the background, a few times a day. |
| **The Minecraft launcher** | Each time you open Minecraft, the snap checks for a newer launcher and downloads it (the window from [[First Start]]). |
| **Minecraft** | *Latest release* always starts the newest version. Installations you made for a particular version stay on that version. |

To update the snap straight away:

```
sudo snap refresh mc-installer
```

Close Minecraft first. If it says *has running apps* although nothing is open, see [[Troubleshooting]].

## Mods after a Minecraft update

Mods are made for one Minecraft version. Your Fabric profiles stay on their version, so a Minecraft update doesn't break them. When you want to move to a newer version, open MC Mods and press **Upgrade…** on the profile: it shows which of your mods have a build for the new version before it changes anything. See [[Mods]].

## Try new versions early

New snap versions go to the *candidate* channel for testing before everyone gets them. To help test:

```
sudo snap refresh mc-installer --candidate
```

Each new candidate has a *Call for testing* [issue](https://github.com/kz6fittycent/mc-installer/issues) where you can say how it went. To go back to the normal version:

```
sudo snap refresh mc-installer --stable
```
