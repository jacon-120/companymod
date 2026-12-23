# Company mods

Mods for **Lethal Company v81**: new ones, and popular ones fixed or updated for v81. Get a whole pack quickly, or pick
mods one by one.

| | What you get | What you import |
|---|---|---|
| **[JohnPack](#johnpack)** | 15 mods: `/reload`, the mystery box, the bat, skills, the casino, upgrades, emotes | 1 zip |
| **[JohnCompany2](#johncompany2)** | 18 mods: most of JohnPack (not `/reload`), plus the Demogorgon, Nightmare Freddy, the vending machine and more | 15 zips |
| **[One by one](#one-by-one)** | only the mods you choose | 1 zip per mod |
| **[CrewComms](#crewcomms)** | talk to [LethalBots](https://thunderstore.io/c/lethal-company/p/TRizzle/LethalBots/) bots in your own words, by voice or chat | 1 zip, plus LethalBots |

Whichever you pick, everyone in the lobby needs the same mods and versions, apart from those marked "just you" or
"host only" below.

## JohnPack

**[Download JohnPack 1.0.0](https://github.com/jacon-120/companymod/raw/main/releases/JohnPack-1.0.0-for-friends.zip)** (2 MB), then follow `SETUP.txt` inside it. In short:

1. Unzip the download once. Leave the JohnPack zip inside it zipped.
2. In [r2modman](https://thunderstore.io/c/lethal-company/p/ebkr/r2modman/), make a new Lethal Company profile.
3. From the **Online** tab, install [the seven mods below](#from-the-online-tab).
4. **Settings > Import local mod**: choose `CompanyMods-JohnPack-1.0.0.zip`.
5. Click **Start modded**.

## JohnCompany2

**[Download JohnCompany2 1.2.1](https://github.com/jacon-120/companymod/raw/main/releases/JohnCompany2-1.2.1-for-friends.zip)** (28 MB), then follow `SETUP.txt` inside it. In short:

1. Unzip the download once. Leave the 15 mod zips in its `mods` folder zipped.
2. In r2modman, make a new Lethal Company profile.
3. From the **Online** tab, install [the seven mods below](#from-the-online-tab).
4. **Settings > Import local mod**: add the 15 zips one at a time.
5. Click **Start modded**.

## From the Online tab

Both packs need these. They're other people's mods, so they come from Thunderstore instead of this page. Their own
dependencies install with them.

| Mod | By | Version | What it does |
|---|---|---|---|
| BepInExPack | BepInEx | 5.4.2305 | Loads the mods. Always needed. |
| LethalLib | Evaisa | 1.2.0 | Library for mods that add items or monsters. |
| LethalCasino | mrgrm7 | 1.1.3 | A casino at the Company: slots, roulette, blackjack, the wheel. Needs LethalCasinoFix on v81. |
| Lategame_Upgrades | malco | 3.14.3 | Ship and player upgrades you buy in the terminal. Use it with CSyncFix. |
| TooManyEmotes | FlipMods | 2.3.17 | Over 300 emotes and an emote wheel. |
| CoilHeadStare | TwinDimensionalProductions | 1.1.0 | Coil-heads slowly turn their head to look at you. |
| Hold_Scan_Button | FutureSavior | 1.1.2 | Hold right-click to keep scanning. Just for you. |

## One by one

1. In r2modman, make or pick a Lethal Company profile. Install **BepInExPack** 5.4.2305 from the **Online** tab.
2. Find your mod below. If "Also needs" names something, install that from the **Online** tab too, in the version
   [listed above](#from-the-online-tab).
3. Download the mod's zip and don't unzip it.
4. **Settings > Import local mod**: choose the zip. Repeat for each mod, then click **Start modded**.

**Don't import a mod you already have from a pack**, or it will be in the profile twice. The last two columns show what
each pack already has. So you can add ChatTimestamps to JohnPack, or ReloadLastSave to JohnCompany2.

| Mod | Zip | What it does | Who needs it | Also needs | In JohnPack | In JohnCompany2 |
|---|---|---|---|---|---|---|
| **ReloadLastSave** 1.0.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-ReloadLastSave-1.0.0.zip) | Bad day? The host types `/reload` in chat and the whole lobby goes back to the last save, from before you landed. Nobody quits or rejoins. Works on a moon, in orbit, after a wipe and after being fired. | everyone |  | yes | new, not in it |
| **WipeRestart** 1.0.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-WipeRestart-1.0.0.zip) | After the whole crew dies, the host types `/restart` in chat for a fresh run from day 1 (or turn on auto-restart with a countdown and `/cancel`). | host only |  | yes | yes |
| **MysteryBox** 1.0.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-MysteryBox-1.0.0.zip) | A mystery box in the ship: pay 80 credits, it spins and hands you a random item. Sometimes it laughs and vanishes for the round (you get your credits back). | everyone | LethalLib | yes | yes |
| **HomeRunBat** 1.0.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-HomeRunBat-1.0.0.zip) | A baseball bat in the store (75): long wind-up, lightning-fast swing that knocks monsters back and launches crewmates. | everyone | LethalLib | yes | yes |
| **QuotaPace** 1.0.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-QuotaPace-1.0.0.zip) | The ship's DEADLINE screen also shows what's still needed for quota and the pace per day, counting scrap already on the ship. | just you |  | yes | yes |
| **ChatTimestamps** 1.0.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-ChatTimestamps-1.0.0.zip) | Every chat line gets the in-game time, e.g. `[2:41 PM]`. | just you |  |  | yes |
| **LethalProgressionUpdated** 1.4.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-LethalProgressionUpdated-1.4.0.zip) | Earn XP and levels, spend skill points on stamina, health regen, battery, an extra hand slot, loot value and oxygen (pause menu > Skills). Stoneman's LethalProgression, fixed for v81. | everyone |  | yes | yes |
| **HackPadUpdated** 1.2.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-HackPadUpdated-1.2.0.zip) | A store item that opens/closes big doors and switches off turrets from up close. willis81808's HackPad, fixed for v81. | everyone | LethalLib | yes | yes |
| **KindTeleportersUpdated** 1.1.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-KindTeleportersUpdated-1.1.0.zip) | Teleporters no longer make you drop the item in your hands, only the rest. stormytuna's Kind Teleporters, rebuilt for v81. | everyone | LethalLib | yes | yes |
| **LaserControlFixed** 0.2.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-LaserControlFixed-0.2.0.zip) | Laser pointers switch off turrets, steer and fire them, and set off landmines; buy one in the store. Anubis' Laser Control with its multiplayer bugs and log spam fixed. | everyone | LethalLib |  | yes |
| **ExplosivePresentsUpdated** 1.2.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-ExplosivePresentsUpdated-1.2.0.zip) | Presents have a 1 in 10 chance to blow up like a landmine when opened. Hypick's Explosive Presents, fixed for v81. | everyone | LethalLib |  | yes |
| **VileVendingMachineUpdated** 1.2.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-VileVendingMachineUpdated-1.2.0.zip) | A vending machine beside a facility door: trade it scrap for a Company Cola... or get crushed into one. MeatBallDemon's Vile Vending Machine, fixed for v81. | everyone | LethalLib |  | yes |
| **StrangerThingsUpdated** 0.1.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-StrangerThingsUpdated-0.1.0.zip) | The Demogorgon hunts you inside the facility; flickering lights mean it's near. Scoliosis' Stranger Things mod, fixed for v81. | everyone | LethalLib |  | yes |
| **NightmareFreddyUpdated** 1.2.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-NightmareFreddyUpdated-1.2.0.zip) | Freddles run for your ship: watch them, burn them with a flashlight, or Nightmare Freddy comes. TheWeavers' Nightmare Freddy, fixed for v81. | everyone | LethalLib |  | yes |
| **LethalCasinoFix** 1.0.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-LethalCasinoFix-1.0.0.zip) | Makes mrgrm7's LethalCasino work on v81 (main-menu error, roulette bet display). | everyone | LethalCasino | yes | yes |
| **CSyncFix** 1.0.0 | [download](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-CSyncFix-1.0.0.zip) | Lets the host's Lategame Upgrades settings reach everyone. Without it, each player on v81 uses their own. | everyone | Lategame_Upgrades | yes | yes |

## CrewComms

Talk to your [LethalBots](https://thunderstore.io/c/lethal-company/p/TRizzle/LethalBots/) bots like crewmates. Say a
bot's name and what you want, out loud or in chat, in your own words: "Biscuit, follow me", "hey Biscuit, could you drop
that off at the ship", "everyone except Pickles, wait here", "don't go in there", "kill that", "watch that coil-head".
About 140 orders. A bot left at the ship's terminal becomes a Dispatcher who warns you about monsters over the walkie.
Bots answer in chat and with LethalBots' own voice lines.

**[Download CrewComms 1.0.1](https://github.com/jacon-120/companymod/raw/main/mods/CompanyMods-CrewComms-1.0.1.zip)**
(3.1 MB). Everyone in the lobby needs it, in the same version: 1.0.0 and 1.0.1 don't take each other's orders.

**Never played with bots?** Start with the **[cheat sheet](CrewComms-cheat-sheet.md)**: a first day to play along with, what
the bots' answers mean, what to try when nobody listens, and every order. In the game, a crew manual lies on the desk in
the ship, next to the game's own clipboard.

**Install it on a PC**

1. In [r2modman](https://thunderstore.io/c/lethal-company/p/ebkr/r2modman/), make a new Lethal Company profile.
2. From the **Online** tab, install **LethalBots** by TRizzle (13.1.1). It brings everything else CrewComms needs:
   SpeechRecognitionAPI, CSync, InputUtils, LethalLib, BepInExPack and its NavMesh mods.
3. Download the CrewComms zip above and don't unzip it.
4. **Settings > Import local mod**: choose `CompanyMods-CrewComms-1.0.1.zip`.
5. Click **Start modded**. In a game with bots, say "Biscuit?" into your microphone (it must be on in the game's
   settings). A bot answers in chat.

**Coming from 1.0.0?** Do steps 3 to 5 in the profile you have. Afterwards the mod list should show 1.0.1. Your settings
stay.

Don't also install LethalBotsCommands or LC_VEGA: they listen for voice commands too. Speech recognition runs offline,
on your own PC. The cheat sheet is also in the mod's folder, as a page with a search box: `cheatsheet.html` (r2modman:
**Settings > Browse profile folder**, then the CrewComms folder in `BepInEx/plugins`). Open it in a browser. CrewComms
has been tested with LethalBots on its own, not yet with the packs above.

## How it was tested

An automated test hosts a lobby in v81 and plays through every feature. Each pack was tested as a whole. It was always a
single host, so nothing here has been tested with several real players yet. Not every mix of single mods was tested.
CrewComms was tested the same way with three bots: every order was given in the game at least once and its result
checked, and every phrase on its cheat sheet and in its manual was checked too. One person has played 1.0.0 with a real
voice. 1.0.1 fixes what that turned up, and has only been played by the test so far.

## The updated mods

The originals of the "Updated" mods no longer work on v81: game methods changed, pre-v73 networking no longer runs,
or a library they need is broken. LethalCasino is closed source, so it is fixed by a separate patch (LethalCasinoFix)
instead of an updated copy. Laser Control still runs on v81; the Fixed release fixes its bugs. The updates keep
the originals' plugin GUIDs and config files, so **don't install an original next to its update**. Each update's page
lists what was broken, what changed, and credits the author. Their licences (MIT, GPL-3.0) are included in their
packages. The Demogorgon (Stranger Things) and Nightmare Freddy (Five Nights at Freddy's) are fan mods, not affiliated
with those series.

## Changes

**CrewComms**

- **1.0.1**: talk in your own words, "don't ...", "everyone except ...", bots that lie low near eyeless dogs, orders after
  5 PM, a crew manual in the ship, a new cheat sheet, and fixes for the terminal, the teleporter and walkie-talkies. The
  full list is in the zip's changelog. Everyone has to update.
- **1.0.0**: first version.

**JohnPack**

- **1.0.0**: first version. Ten mods in one zip, with the new ReloadLastSave (`/reload`).

**JohnCompany2**

- **1.2.1**: added CSyncFix, so the host's Lategame Upgrades settings reach everyone.
- **1.2.0**: added TooManyEmotes, Lategame Upgrades, LethalCasino (with LethalCasinoFix), CoilHeadStare,
  LethalProgressionUpdated, and two new mods: MysteryBox and HomeRunBat.
- **1.1.0**: added Explosive Presents, Kind Teleporters, Stranger Things and Nightmare Freddy. Hold Scan Button is now
  FutureSavior's original (it works on v81). Laser Control is now LaserControlFixed.
- **1.0.0**: first version.
