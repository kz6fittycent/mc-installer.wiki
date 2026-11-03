# Mods

Minecraft can't load mods on its own: it needs a **mod loader**. Putting `.jar` files in the `mods` folder does nothing until one is installed. From 15.0 the snap includes a **Minecraft Mods** app that installs the [Fabric](https://fabricmc.net) loader for you, with no Java or installer download needed.

![The Minecraft Mods app](https://raw.githubusercontent.com/kz6fittycent/mc-installer/master/docs/screenshots/mods-app.png)

Open it from the app grid (**Minecraft Mods**), or right-click the **Minecraft** icon and choose **Set Up Mods**. In a terminal it's `mc-installer.mods`.

![Right-click the Minecraft icon for Set Up Mods](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-installer/images/app-menu-set-up-mods.png)

## Install Fabric

1. **Close the Minecraft launcher.** It rewrites its list of profiles when it closes, which would undo the change. While it's open, the app says so and the button waits.
2. Choose the **Minecraft version** your mods are made for. If you're joining a server, choose the server's version.
3. Leave **Also install Fabric API** on. Most mods need it.
4. Press **Install Fabric**.

![After installing: Fabric 26.2 with its mods](https://raw.githubusercontent.com/kz6fittycent/mc-installer/master/docs/screenshots/mods-app-installed.png)

The launcher now has a **Fabric** profile for that version, for example *Fabric 26.2*. Choose it next to the Play button and press Play. The first start takes a little longer while the launcher downloads Fabric's files.

![The launcher with Fabric 26.2 chosen next to Play](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-installer/images/launcher-home.png)

The title screen says it's modded, in the bottom-left corner.

![The title screen with Fabric: Minecraft 26.2 (Modded)](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-installer/images/game-title.png)

### Already have Fabric?

The app finds every Fabric profile in the launcher, including ones made with Fabric's own installer, and lists them under **Your Fabric profiles** with their mods. When you choose a version that already has one, the button says **Update Fabric**: it updates that profile's Fabric loader (and Fabric API, if switched on) and keeps its name, its mods folder, your other mods and your worlds.

## Add mods

Under **Your Fabric profiles**, press **Open mods folder** and put the mod `.jar` files there. Each mod must be:

- a **Fabric** mod (Forge, NeoForge and Quilt mods don't work with Fabric)
- made for **the same Minecraft version** as the profile

![A mods folder with Fabric API, Iris, Library Ferret and Sodium](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-installer/images/files-mods-folder.png)

Download mods only from sites you trust, such as [Modrinth](https://modrinth.com). A mod is a program, and it can do anything you can do on your computer.

### One folder per version

A Fabric profile the app makes has its own game folder, `~/snap/mc-installer/current/.minecraft/profiles/fabric-<version>/`, with its own `mods`, settings and worlds. (A profile made with Fabric's own installer usually shares the normal `.minecraft/mods` folder instead; **Open mods folder** always opens the right one.) Mods for one Minecraft version never load on another, and your normal (unmodded) Minecraft keeps its own worlds.

To play a world from your normal Minecraft with mods, copy its folder from `~/snap/mc-installer/current/.minecraft/saves/` into the profile's `saves` folder. Make a copy rather than moving it: some mods change worlds in ways that can't be undone.

## Joining a server that has mods

Some mods only run on the server, and you don't need anything. Others add new blocks, items or creatures, and every player needs them too. If you're missing one, the server disconnects you with **Connection Lost**, often mentioning *registry entries* and the name of a mod (here, *libraryferret*).

![Connection Lost: registry entries unknown, libraryferret](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-installer/images/game-connection-lost.png)

1. Ask the server owner for the Minecraft version and the list of mods players need. (Servers run with [Minecraft Server Installer](https://github.com/kz6fittycent/mc-server-installer/wiki/Mods) show it on their Mods screen as *players need it too*.)
2. Install Fabric for that version, as above.
3. Download each mod for that version from Modrinth and put it in the profile's mods folder.
4. Start the Fabric profile and join the server.

## If something goes wrong

![Close the Minecraft launcher before installing](https://raw.githubusercontent.com/kz6fittycent/mc-installer/master/docs/screenshots/mods-app-launcher-open.png)

| You see | What to do |
| --- | --- |
| *Close the Minecraft launcher before installing* | Quit the launcher (and the game) and wait a moment. The button comes back by itself. |
| *Open Minecraft once and sign in first* | The launcher hasn't been set up yet. Open Minecraft, sign in, close it, then try again. |
| *Couldn't reach …* | Check the internet connection. The app needs `meta.fabricmc.net` and `modrinth.com`. |
| There's no Fabric profile in the launcher | Make sure the launcher was closed while you installed, then install again. |
| Minecraft shows an *Incompatible mods* screen | It names the mod. Remove that mod, or get the build made for the profile's Minecraft version. Some mods also need other mods: the screen says which. |
| Minecraft closes straight after starting | Open the profile's `logs/latest.log` (next to its `mods` folder). The last lines usually name the mod at fault. |

Still stuck? Open an [issue](https://github.com/kz6fittycent/mc-installer/issues) and attach `logs/latest.log`.
