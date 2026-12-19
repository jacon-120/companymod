# JohnCompany2

Eighteen mods for **Lethal Company v81**. Five are new. The other thirteen are popular mods: four still work as they
are, and nine are fixed or updated for v81, including content mods with new monsters and items. All eighteen were
play-tested together in v81 by an automated test that hosts a lobby and plays through every feature (single host; not
yet tested with several players).

## Download and install

**[Download JohnCompany2 1.2.1](releases/JohnCompany2-1.2.1-for-friends.zip)** (28 MB), then follow `SETUP.txt` inside it. In short:

1. Unzip the download once. Leave the 15 mod zips in its `mods` folder zipped.
2. In [r2modman](https://thunderstore.io/c/lethal-company/p/ebkr/r2modman/), make a new Lethal Company profile.
3. From the **Online** tab, install these (their dependencies come with them):

   | Mod | By | Version |
   |---|---|---|
   | BepInExPack | BepInEx | 5.4.2305 |
   | LethalLib | Evaisa | 1.2.0 |
   | LethalCasino | mrgrm7 | 1.1.3 |
   | Hold_Scan_Button | FutureSavior | 1.1.2 |
   | TooManyEmotes | FlipMods | 2.3.17 |
   | Lategame_Upgrades | malco | 3.14.3 |
   | CoilHeadStare | TwinDimensionalProductions | 1.1.0 |

4. **Settings > Import local mod**: add the 15 zips one at a time.
5. Click **Start modded**.

Everyone in the lobby needs the same mods and versions.

## What's in it

| Mod | What it does | Who needs it |
|---|---|---|
| **WipeRestart** | After the whole crew dies, the host types `/restart` in chat for a fresh run from day 1 (or turn on auto-restart with a countdown and `/cancel`). | host only |
| **ChatTimestamps** | Every chat line gets the in-game time, e.g. `[2:41 PM]`. | just you |
| **QuotaPace** | The ship's DEADLINE screen also shows what's still needed for quota and the pace per day, counting scrap already on the ship. | just you |
| **Hold Scan Button** | Hold right-click to keep scanning. FutureSavior's original, which still works on v81. | just you |
| **VileVendingMachineUpdated** | A vending machine beside a facility door: trade it scrap for a Company Cola... or get crushed into one. MeatBallDemon's Vile Vending Machine, fixed for v81. | everyone |
| **HackPadUpdated** | A store item that opens/closes big doors and switches off turrets from up close. willis81808's HackPad, fixed for v81. | everyone |
| **LaserControlFixed** | Laser pointers switch off turrets, steer and fire them, and set off landmines; buy one in the store. Anubis' Laser Control with its multiplayer bugs and log spam fixed. | everyone |
| **ExplosivePresentsUpdated** | Presents have a 1 in 10 chance to blow up like a landmine when opened. Hypick's Explosive Presents, fixed for v81. | everyone |
| **KindTeleportersUpdated** | Teleporters no longer make you drop the item in your hands, only the rest. stormytuna's Kind Teleporters, rebuilt for v81. | everyone |
| **StrangerThingsUpdated** | The Demogorgon hunts you inside the facility; flickering lights mean it's near. Scoliosis' Stranger Things mod, fixed for v81. | everyone |
| **NightmareFreddyUpdated** | Freddles run for your ship: watch them, burn them with a flashlight, or Nightmare Freddy comes. TheWeavers' Nightmare Freddy, fixed for v81. | everyone |
| **TooManyEmotes** | Over 300 emotes and an emote wheel (FlipMods' original, works on v81). | everyone |
| **Lategame Upgrades** | Ship and player upgrades you buy in the terminal. malco's original, works on v81; its settings come from the host (with the included CSyncFix). | everyone |
| **LethalCasino** + **LethalCasinoFix** | A casino at the Company: slots, roulette, blackjack, the wheel. mrgrm7's original plus our small fix for v81 (main-menu error, roulette bet display). | everyone |
| **CoilHeadStare** | Coil-heads slowly turn their head to look at you. The original, works on v81. | everyone |
| **LethalProgressionUpdated** | Earn XP and levels, spend skill points on stamina, health regen, battery, an extra hand slot, loot value and oxygen (pause menu > Skills). Stoneman's LethalProgression, fixed for v81. | everyone |
| **MysteryBox** | A mystery box in the ship: pay 80 credits, it spins and hands you a random item. Sometimes it laughs and vanishes for the round (you get your credits back). | everyone |
| **HomeRunBat** | A baseball bat in the store (75): long wind-up, lightning-fast swing that knocks monsters back and launches crewmates. | everyone |

## The updated mods

The originals of the "Updated" mods no longer work on v81: game methods changed, pre-v73 networking no longer runs,
or a library they need is broken. LethalCasino is closed source, so it is fixed by a separate patch (LethalCasinoFix)
instead of an updated copy. Laser Control still runs on v81; the Fixed release fixes its bugs. The updates keep
the originals' plugin GUIDs and config files, so **don't install an original next to its update**. Each update's page
lists what was broken, what changed, and credits the author. Their licences (MIT, GPL-3.0) are included in their
packages. The Demogorgon (Stranger Things) and Nightmare Freddy (Five Nights at Freddy's) are fan mods, not affiliated
with those series.

The pack also includes **CSyncFix**, a small patch for CSync, the library Lategame Upgrades uses to send the host's
settings to everyone. On v81 CSync doesn't work without it, and each player would use their own settings.

## Changes

- **1.2.1**: added CSyncFix, so the host's Lategame Upgrades settings reach everyone.
- **1.2.0**: added TooManyEmotes, Lategame Upgrades, LethalCasino (with LethalCasinoFix), CoilHeadStare,
  LethalProgressionUpdated, and two new mods: MysteryBox and HomeRunBat.
- **1.1.0**: added Explosive Presents, Kind Teleporters, Stranger Things and Nightmare Freddy. Hold Scan Button is now
  FutureSavior's original (it works on v81). Laser Control is now LaserControlFixed.
- **1.0.0**: first version.
