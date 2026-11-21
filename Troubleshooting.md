# Troubleshooting

## The launcher

| You see | What to do |
| --- | --- |
| *Download failed! Please check your internet connection and retry.* | Check your internet connection and press **Retry Download**. |
| Nothing happens when you open Minecraft | Run `mc-installer` in a terminal and look at what it prints. Include that if you open an issue. |
| The launcher asks you to sign in every time | Open an [issue](https://github.com/kz6fittycent/mc-installer/issues) with your Linux version (`lsb_release -a`). |
| `snap refresh` says *has running apps*, but no Minecraft window is open | The launcher sometimes keeps running, hidden, after the game crashes. Stop it with `pkill -f minecraft-launcher`, then refresh again. |
| Clicking in the launcher does nothing, or menus close by themselves | Try the **Tab** and **Enter** keys to get through, and open an issue saying which graphics card you have. |

## The game

| You see | What to do |
| --- | --- |
| The game window is see-through or black | Update the snap (`sudo snap refresh mc-installer`); versions before 14.3 had this problem on some NVIDIA PCs. |
| On a laptop with two graphics cards, the game is slow | Right-click **Minecraft** in the app grid and choose **Launch using Discrete Graphics Card**. |
| The launcher says **Exit code: 6** each time you quit Minecraft 26.3 | Fixed in version 17.2 (revision 665): update the snap (`sudo snap refresh mc-installer`). Your worlds were saved before it happened. |
| In Minecraft 26.3 the game window has no title bar or border | A Minecraft 26.3 issue on the GNOME desktop, not caused by the snap. Press **F11** for full screen, hold **Super** and drag to move the window, or press **Super+Up** to maximize it. |
| A robotic voice reads out the menus | That's the Narrator. Press **Ctrl+B** to turn it off, or use **Options › Accessibility › Narrator**. To stop Ctrl+B turning it on by accident, untick **Narrator Hotkey** there. |
| *Couldn't load Narrator library* in the logs | Harmless: only the narrator (text-to-speech) is affected. |
| The game closes straight after starting | Look at the last lines of `logs/latest.log` (see [[Files and Backups]]). With mods, it usually names the mod at fault. |

## Servers

| You see | What to do |
| --- | --- |
| *Incompatible version* or *Outdated client/server* | Play the server's Minecraft version: see [[Playing on a Server]]. |
| **Connection Lost** mentioning *registry entries*, or a mod | The server needs a mod you don't have, or a newer version of one. Open MC Mods: from 17.1 it offers to fix it. More in [[Mods]], *Joining a server that has mods*. |
| *Can't connect to server* | Check the address, and that the server is running. At home, both computers must be on the same network. |

## Mods

See the table at the end of [[Mods]].

## Still stuck?

Open an [issue](https://github.com/kz6fittycent/mc-installer/issues) and include:

- what you did and what you saw (a screenshot helps)
- `snap info mc-installer | tail -3` (which version you have)
- for game problems, `logs/latest.log`
