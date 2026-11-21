# Mods

Minecraft can't load mods on its own: it needs a **mod loader**. Putting `.jar` files in the `mods` folder does nothing until one is installed. From 15.0 the snap includes a mods app, **MC Mods**, that installs the [Fabric](https://fabricmc.net) loader for you, with no Java or installer download needed. From 16.2 it also finds and installs mods and resource packs from [Modrinth](https://modrinth.com), and imports Modrinth modpacks.

![The MC Mods app](https://raw.githubusercontent.com/kz6fittycent/mc-installer/master/docs/screenshots/mods-app.png)

It has three tabs: **Fabric**, **Mods** and **Resource Packs**. It can also [upgrade a profile and its mods](#upgrade-to-a-new-minecraft-version) to a new Minecraft version. Open it from the app grid (**MC Mods**; it was called *Minecraft Mods* before 16.3), or right-click the **Minecraft** icon and choose **Set Up Mods**. In a terminal it's `mc-installer.mods`.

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

## Upgrade to a new Minecraft version

When a new Minecraft comes out, don't install Fabric for it from scratch: move your profile, mods and all.

1. Close the Minecraft launcher.
2. Under **Your Fabric profiles**, press **Upgrade…** on the profile.
3. Pick the Minecraft version and press **Check Mods**.
4. The app shows what will happen: which mods get a build for the new version, any mods they now need, which resource packs are updated, and which mods can't come along yet. Press **Upgrade**.

![Move “Fabric 26.2” to 26.3?](https://raw.githubusercontent.com/kz6fittycent/mc-installer/master/docs/screenshots/mods-app-upgrade.png)

The profile keeps its game folder, worlds and settings, and is renamed (for example *Fabric 26.2* becomes *Fabric 26.3*). Everything replaced, and every mod that has no build for the new version yet (or that isn't on Modrinth), goes to a `backup-<old version>-<date>` folder next to `mods`. When the missing mods catch up, install them on the **Mods** tab.

Worlds opened in a newer Minecraft can't be opened in the older one again, so copy any world you care about first.

To update all the mods in a profile without changing Minecraft version, pick the profile's own version, marked *just update the mods*.

## Add mods

Open the **Mods** tab.

![Searching Modrinth for mods](https://raw.githubusercontent.com/kz6fittycent/mc-installer/master/docs/screenshots/mods-app-search.png)

1. Under **Install into**, pick the Fabric profile (it says which Minecraft version it's for).
2. Type in the search box. With nothing typed, the most downloaded mods show.
3. Press **Install** next to a mod.

Only Fabric mods that have a build for that profile's Minecraft version, and that run on the player's side, are shown, so whatever you find will load. If a mod needs other mods (Sodium Extra needs Sodium, say), they're installed with it. Pressing **Install** on a mod you already have updates it.

**Installed**, further down, lists every mod in the profile by name, including ones you put there yourself, with a button to remove each. **Open folder** opens the profile's `mods` folder.

Everything comes from Modrinth's own servers and is checked against Modrinth's checksum before it's used. You can still put mod `.jar` files in the folder by hand. Each must be:

- a **Fabric** mod (Forge, NeoForge and Quilt mods don't work with Fabric)
- made for **the same Minecraft version** as the profile

![A mods folder with Fabric API, Iris, Library Ferret and Sodium](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-installer/images/files-mods-folder.png)

Download mods only from sites you trust, such as [Modrinth](https://modrinth.com). A mod is a program, and it can do anything you can do on your computer.

## Resource packs

Resource packs change how the game looks and sounds (textures, animations, sounds). They don't need Fabric. Open the **Resource Packs** tab.

![Searching Modrinth for resource packs](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-installer/images/mods-app-resourcepacks.png)

1. Under **Install into**, pick **Minecraft (no mods)** for the normal game, or a Fabric profile.
2. Search under **Find on Modrinth**, and press **Install**.
3. In the game, open **Options › Resource Packs** and move the pack to the right-hand side to turn it on.

Remove packs from the **Installed** list, the same as mods.

### Packs from other websites (like PureBDcraft)

Some packs aren't on Modrinth. PureBDcraft, for example, is only on [bdcraft.net](https://bdcraft.net/downloads/purebdcraft-minecraft/).

1. Download the pack from its own website. Pick the version made for the Minecraft version you play (PureBDcraft's files end in `MC263` for 26.3, and so on).
2. In MC Mods, open **Resource Packs**, pick the profile under **Install into**, and press **Install from a File…**.
3. Pick the `.zip` you downloaded (it opens in your Downloads folder), then turn the pack on in **Options › Resource Packs**.

Installing a pack with the same file name again replaces it. If the app says the pack is *inside a folder*, the zip has an extra folder around the pack, so Minecraft wouldn't see it: look for the download that is the pack itself.

## Modpacks

A modpack is a set of mods (and their settings) that someone put together, often for a server. The app imports Modrinth modpacks: `.mrpack` files from [Modrinth](https://modrinth.com/modpacks) or a server owner.

1. Close the Minecraft launcher.
2. On the **Fabric** tab, press **Import a Modpack…** and choose the `.mrpack` file.
3. In the launcher, pick the pack's profile (it has the pack's name) and press Play.

The pack gets its own profile and game folder, `~/snap/mc-installer/current/.minecraft/profiles/pack-<name>/`, with the Fabric version it asks for. To update it, import the newer `.mrpack` of the same pack: mods it no longer has are removed, and your worlds and anything you added stay. Only Fabric packs whose files are all on Modrinth are supported.

**Your resource packs, settings, worlds and saved servers don't show up in the new profile at first**, because it has its own folder. Nothing was deleted: they're still in your usual profile. To use your resource packs there too, copy them over, then turn on the one you want under *Options → Resource Packs*:

```
cp -a ~/snap/mc-installer/current/.minecraft/resourcepacks/. ~/snap/mc-installer/current/.minecraft/profiles/pack-<name>/resourcepacks/
```

### One folder per version

A Fabric profile the app makes has its own game folder, `~/snap/mc-installer/current/.minecraft/profiles/fabric-<version>/`, with its own `mods`, settings and worlds. (A profile made with Fabric's own installer usually shares the normal `.minecraft/mods` folder instead; **Open mods folder** always opens the right one.) Mods for one Minecraft version never load on another, and your normal (unmodded) Minecraft keeps its own worlds.

To play a world from your normal Minecraft with mods, copy its folder from `~/snap/mc-installer/current/.minecraft/saves/` into the profile's `saves` folder. Make a copy rather than moving it: some mods change worlds in ways that can't be undone.

## Joining a server that has mods

Some mods only run on the server, and you don't need anything. Others add new blocks, items or creatures, and every player needs them too. If you're missing one, the server disconnects you with **Connection Lost**, often mentioning *registry entries* and the name of a mod (here, *libraryferret*).

![Connection Lost: registry entries unknown, libraryferret](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-installer/images/game-connection-lost.png)

**From 17.1, MC Mods can fix this for you.** After you've been disconnected, open MC Mods (or switch back to it if it's already open). It reads the game's log, works out which mods the server has that your profile is missing or has an older version of, and asks:

![Couldn't join: Update Waystones](https://raw.githubusercontent.com/kz6fittycent/mc-installer/master/docs/screenshots/mods-app-join.png)

Press **Update Mods** (or **Install Mods**), then quit Minecraft, start it again and join. A few things to know:

- Minecraft's message doesn't say which *version* of a mod the server has, so you get the newest one for your Minecraft version. That's what servers normally run. If you still can't join, the server may have an older one: ask whoever runs it.
- It asks once for each failed join. **Not Now** means it won't ask about that one again, but it will if you're disconnected again.
- It only looks at the last few days, and only at Fabric profiles.
- Sometimes a mod's name in the game doesn't match its name on Modrinth, and it can't be found. The dialog says which one: ask the server owner, or search for it on the **Mods** tab.

If the server owner gives you a modpack (`.mrpack`), [import it](#modpacks) and you're done. Otherwise:

1. Ask the server owner for the Minecraft version and the list of mods players need. (Servers run with [Minecraft Server Installer](https://github.com/kz6fittycent/mc-server-installer/wiki/Mods) show it on their Mods screen as *players need it too*.)
2. Install Fabric for that version, as above.
3. On the **Mods** tab, search for each mod and install it.
4. Start the Fabric profile and join the server.

## If something goes wrong

![Close the Minecraft launcher to install Fabric or a modpack](https://raw.githubusercontent.com/kz6fittycent/mc-installer/master/docs/screenshots/mods-app-launcher-open.png)

| You see | What to do |
| --- | --- |
| *Close the Minecraft launcher to install Fabric or a modpack* | Quit the launcher (and the game) and wait a moment. The buttons come back by themselves. Mods and resource packs can be installed while it's open; they take effect next time the game starts. |
| *Open Minecraft once and sign in first* | The launcher hasn't been set up yet. Open Minecraft, sign in, close it, then try again. |
| *Couldn't reach …* | Check the internet connection. The app needs `meta.fabricmc.net`, `modrinth.com` and `piston-meta.mojang.com`. |
| *There's no Fabric version of this mod for Minecraft …* | The mod hasn't been updated for that version yet. Pick a profile for an older Minecraft version, or wait: mods usually catch up within days or weeks. |
| *… needs …, which has no Fabric version …* | A mod it needs hasn't caught up yet, as above. |
| *Only Fabric modpacks are supported* | The pack is for Forge, NeoForge or Quilt. Look for a Fabric version of the pack. |
| A resource pack doesn't show in the game | Check that you installed it into the profile you're playing, then turn it on in **Options › Resource Packs**. A pack made for an older Minecraft version may be shown as incompatible or turned off: get the one for your version. |
| There's no Fabric profile in the launcher | Make sure the launcher was closed while you installed, then install again. |
| Minecraft shows an *Incompatible mods* screen | It names the mod. Remove that mod, or get the build made for the profile's Minecraft version. Some mods also need other mods: the screen says which. |
| *Not found on Modrinth: …* when fixing a failed join | The mod's name in the game isn't its name on Modrinth. Ask the server owner which mod it is, then install it on the **Mods** tab. |
| Minecraft closes straight after starting | Open the profile's `logs/latest.log` (next to its `mods` folder). The last lines usually name the mod at fault. |

Still stuck? Open an [issue](https://github.com/kz6fittycent/mc-installer/issues) and attach `logs/latest.log`.
