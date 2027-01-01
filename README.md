<p align="center"><img src="docs/icon.png" width="96" alt=""></p>
<h1 align="center">Satchel</h1>
<p align="center">Your Destiny 2 inventory over the game, on one key. Very light.</p>

![Inventory](docs/inventory.webp)

Press **F7** in the game to see everything you own, drag an item to where you want it, and press the key again to go back.

## What it does

### Items
Weapons, armor, the postmaster and the vault, sorted by weapon type. Every tile shows power, element, tier and the champion it stuns. Click one for its stats and perks.

![An item's card](docs/card.webp)

### All three characters at once
The button left of the character names puts everyone side by side, with the vault next to them.

![All characters](docs/all.webp)

### Optimizer
Finds the best armor you own for the stats you ask for: ranges, order of importance, exotics, set bonuses, stat mods and subclass. It is modelled on the Loadout Optimizer in [Destiny Item Manager](https://github.com/DestinyItemManager/DIM). Mods are suggested, not inserted.

![Optimizer](docs/optimizer.webp)

### Vendors and bounties
What each vendor sells, and how far along your bounties are. Bungie lets no app buy or pick them up, so that part stays in the game.

![Vendors](docs/vendors.webp)
![Bounties](docs/bounties.webp)

### Small window
The button with the little screen on it switches to a small window for a corner of the game, and back.

<p align="center"><img src="docs/small.webp" width="380" alt="The small window"></p>

### Pin, drag and opacity
- **Pin** keeps either window always on top. Without it, Satchel goes away when you click back into the game.
- **Drag** a window by its top bar. It opens there again next time.
- **Opacity** is set for each window in Settings.

<p align="center"><img src="docs/settings.webp" width="600" alt="Settings"></p>

### Eight color themes

![Themes](docs/themes.webp)

*The pictures use a made-up inventory.*

## Keys

| | |
|---|---|
| **F7** | Show or hide (can be changed in Settings) |
| **Drag** | Move an item |
| **Shift + click** | Send an item to the vault, or from the vault to the character |
| **Click** | Details |
| **F5** | Refresh |
| **Esc** | Close |

The X keeps Satchel in the system tray, where it can be quit.

## How light

| | |
|---|---|
| Program | about 1.4 MB, one file |
| In the tray | about 5 MB of memory of its own |
| Open | about 20 MB of its own, 40 MB in all |

It is written in Rust straight on top of Windows, with no browser inside. Only the Bungie sign-in opens a browser window, once.

## Install and update

Get `Satchel.exe` from the [latest release](https://github.com/xrouk/satchel/releases/latest) and put it in a folder of its own. It needs 64-bit Windows 10 or 11. It is not code-signed, so Windows may warn about an unknown publisher: click **More info**, then **Run anyway**.

The first time, it walks you through making a free Bungie key, because Bungie wants one per app. The key and your sign-in are kept encrypted for your Windows user.

**About > Check for updates** downloads the newest version, checks it, puts it in place and starts it again. GitHub is only asked when you press the button.

## License

Satchel is free to download and use, but it is not open source: the source code is not published, and all rights are reserved.

---

Made by Rouk using Claude. Not affiliated with Bungie. Destiny art and icons belong to Bungie.
