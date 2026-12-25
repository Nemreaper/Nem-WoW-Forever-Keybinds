# Nem WoW Forever Keybinds

Consistent PvE keybind layouts, universal macros, and ready-to-import **Myslot** profiles for all 9 World of Warcraft: Forever classes and 28 PvE specs (client **1.60.1**, PvE only).

[Download latest release (ZIP)](https://github.com/Nemreaper/Nem-WoW-Forever-Keybinds/releases/latest) · [Download PvE keybinds](https://raw.githubusercontent.com/Nemreaper/Nem-WoW-Forever-Keybinds/main/Nem%20Keybinds%20-%20PvE.xlsx) · [Download PvE macros](https://raw.githubusercontent.com/Nemreaper/Nem-WoW-Forever-Keybinds/main/Nem%20Macros%20-%20PvE.xlsx) · [Browse Myslot imports](Myslot-Imports/PvE) · [Retail 12.1.7 version](https://github.com/Nemreaper/Nem-WoW-Keybinds) · [Nem's Nexus Discord](https://discord.gg/jCp23AmQ6P)

![Nem WoW Forever Keybinds cover showing the PvE keybind and macro workbooks](images/cover.png)

*Every class shares the same 70-row PvE muscle-memory skeleton (70 rows: 52 cover the 60 main action-bar slots (F-key rows hold three each), 6 are Shift variants that share a base button, and 12 are native bindings or placeholders) as [Nem WoW Keybinds (Retail)](https://github.com/Nemreaper/Nem-WoW-Keybinds), adapted for WoW Forever `1.60.1` abilities, classic stance and form bonus bars, totems, seals, blessings, curses, and proven utility/healer downranks.*

## What is included

Download the complete bundle from the [latest GitHub release](https://github.com/Nemreaper/Nem-WoW-Forever-Keybinds/releases/latest), or open any individual file below. This repo is **PvE only** for now because WoW Forever does not currently have rated arena.

| File / Folder | Contents |
|---|---|
| [Nem Keybinds - PvE.xlsx](Nem%20Keybinds%20-%20PvE.xlsx) | PvE keybind layouts for all 9 classes / 28 profiles (`Warrior` through `Shaman`), `Binds` overview, and `PvE Macros` quick reference. |
| [Nem Macros - PvE.xlsx](Nem%20Macros%20-%20PvE.xlsx) | Full PvE macro master across all 9 class tabs and `Shared Macros`, with a third column labeling `Character` (`<= 30` per class) vs `General` pool macros. |
| [Myslot-Imports/PvE/](Myslot-Imports/PvE) | 28 ready-to-import PvE Myslot profiles (3 specs per class, with Druid split into Balance, Feral Cat, Feral Bear, and Restoration). |

## How to import with Myslot

1. **Install Myslot:** Install the **Myslot** addon for WoW Forever (`1.60.1`) and log into the character and spec you want to set up.
2. **Back up your current bars and macros first:** Type `/myslot` in-game, click **Export**, and save your current profile string somewhere safe. Myslot clears empty slots on enabled action bars during import, so protect any unrelated bars in Myslot's import options and make sure you have free space in your General and Character macro tabs (each class stays within WoW's 30 Character macro limit).
3. **Grab your spec's `.txt` file:** Browse [Myslot-Imports/PvE/](Myslot-Imports/PvE) in this repository and open your spec's `.txt` file, or download the ZIP bundle from [GitHub Releases](https://github.com/Nemreaper/Nem-WoW-Forever-Keybinds/releases/latest) and extract it.
4. **Paste and import:** Copy the entire text of your spec's `.txt` file, open `/myslot` in-game, paste it into the text box, and click **Import**.
5. **Review your bars, keybinds, and macros:** Verify your action bars, class macros, and keybinds, then swap in your own consumables, racial, and trinkets.

### Forever `1.60.1` import notes

- **1:1 Retail muscle-memory parity:** Core attacks (`1`–`4`), burst macros (`Shift+1`–`Shift+4`), cleave/execute/kick (`Q`/`E`/`R`), defensives (`T`/`G`/`V`), and CC/mobility (`F`/`C`/`Z`/`X`) mirror [Nem WoW Keybinds](https://github.com/Nemreaper/Nem-WoW-Keybinds) so switching between Retail and Forever keeps your hands on the same keys.
- **Classic Forever adaptations:** Built around Forever `1.60.1` custom abilities, Warrior/Druid/Rogue stance and form bonus bars, Shaman totems, Paladin seals and blessings, Warlock curses, self-placed Hunter traps (no invalid `[@cursor]` on traps), and verified utility/healer downranks on modifier branches where useful.
- **Shared General macros:** `zFind` (`Y`), `zLeave` (`Shift+Y`, `/run C_PartyInfo.LeaveParty()`), `Healthstone` (`Ctrl+V`), `Self Heal` (`Major Healthstone` + `Major Healing Potion`, shared across all 8 non-Paladin classes), `GCure 1`–`GCure 3` (Paladin/Druid General-pool party-cure fallback on `F4`–`F6` / `Shift+F4`–`Shift+F6`, currently unverified in-game), and `TP1`–`TP3` / `T1`–`T3` live in the General macro pool so every class stays cleanly within WoW's 30 Character macro limit. Rebind or remove `Shift+Y` if you do not want a quick-leave hotkey.
- **Level-60 consumables & fresh-60 ranks:** `Ctrl+G` defaults to **Limited Invulnerability Potion**, and `F10`–`F12` / `Shift+F10`–`Shift+F12` hold level-60 raid consumables (Major Healing Potion, Major Mana/Mighty Rage Potion, Elixir of the Mongoose / Flasks, Dark Rune, Elemental Sharpening Stone / Brilliant Wizard Oil, and buff food). Replace the sample items, racial (`Ctrl+R`), and trinket (`Ctrl+T`) with your own. Direct baseline spells use Phase 5/6 level-60 max ranks (including AQ20/codex ranks such as *Serpent Sting IX*, *Aspect of the Hawk VII*, *Battle Shout VII*, *Feint V*, or *Prayer of Fortitude II*); fresh-60 characters who have not yet learned a book/codex rank can drag their current highest rank onto that slot.

## Browse Myslot profiles by class

| Class | PvE Profiles |
|---|---|
| Druid | [Balance](Myslot-Imports/PvE/Druid/Balance-Druid-PvE.txt) · [Feral (Bear)](Myslot-Imports/PvE/Druid/Feral-Bear-Druid-PvE.txt) · [Feral (Cat)](Myslot-Imports/PvE/Druid/Feral-Cat-Druid-PvE.txt) · [Restoration](Myslot-Imports/PvE/Druid/Restoration-Druid-PvE.txt) |
| Hunter | [Beast Mastery](Myslot-Imports/PvE/Hunter/Beast-Mastery-Hunter-PvE.txt) · [Marksmanship](Myslot-Imports/PvE/Hunter/Marksmanship-Hunter-PvE.txt) · [Survival](Myslot-Imports/PvE/Hunter/Survival-Hunter-PvE.txt) |
| Mage | [Arcane](Myslot-Imports/PvE/Mage/Arcane-Mage-PvE.txt) · [Fire](Myslot-Imports/PvE/Mage/Fire-Mage-PvE.txt) · [Frost](Myslot-Imports/PvE/Mage/Frost-Mage-PvE.txt) |
| Paladin | [Holy](Myslot-Imports/PvE/Paladin/Holy-Paladin-PvE.txt) · [Protection](Myslot-Imports/PvE/Paladin/Protection-Paladin-PvE.txt) · [Retribution](Myslot-Imports/PvE/Paladin/Retribution-Paladin-PvE.txt) |
| Priest | [Discipline](Myslot-Imports/PvE/Priest/Discipline-Priest-PvE.txt) · [Holy](Myslot-Imports/PvE/Priest/Holy-Priest-PvE.txt) · [Shadow](Myslot-Imports/PvE/Priest/Shadow-Priest-PvE.txt) |
| Rogue | [Assassination](Myslot-Imports/PvE/Rogue/Assassination-Rogue-PvE.txt) · [Combat](Myslot-Imports/PvE/Rogue/Combat-Rogue-PvE.txt) · [Subtlety](Myslot-Imports/PvE/Rogue/Subtlety-Rogue-PvE.txt) |
| Shaman | [Elemental](Myslot-Imports/PvE/Shaman/Elemental-Shaman-PvE.txt) · [Enhancement](Myslot-Imports/PvE/Shaman/Enhancement-Shaman-PvE.txt) · [Restoration](Myslot-Imports/PvE/Shaman/Restoration-Shaman-PvE.txt) |
| Warlock | [Affliction](Myslot-Imports/PvE/Warlock/Affliction-Warlock-PvE.txt) · [Demonology](Myslot-Imports/PvE/Warlock/Demonology-Warlock-PvE.txt) · [Destruction](Myslot-Imports/PvE/Warlock/Destruction-Warlock-PvE.txt) |
| Warrior | [Arms](Myslot-Imports/PvE/Warrior/Arms-Warrior-PvE.txt) · [Fury](Myslot-Imports/PvE/Warrior/Fury-Warrior-PvE.txt) · [Protection](Myslot-Imports/PvE/Warrior/Protection-Warrior-PvE.txt) |

## Using the spreadsheets

1. Open [Nem Keybinds - PvE.xlsx](Nem%20Keybinds%20-%20PvE.xlsx) in Excel or a compatible spreadsheet viewer.
2. Read the **Binds** tab to see the shared key roles, then open your class tab and spec column. Dark rows show the base key; lighter rows below show `Shift`.
3. For manual macro setup or customization, open [Nem Macros - PvE.xlsx](Nem%20Macros%20-%20PvE.xlsx), check your class tab and **Shared Macros**, and copy the macro text into WoW's `/macro` window.

## Verification and community testing

- **DB2-verified (`1.60.1.71542`) & Rules 1–12 hardened:** Every spell and item ID in this release (`1,814` verified class, pet, racial, and utility spells cross-checked against all `5,257` live-learnable Forever `1.60.1.71542` DB2 spells; `0` guessed IDs; `0` empty main-bar slots across `60` main action-bar slots per spec and `1,873` reported placements — `1,804` main/Alt slots plus `69` bonus-bar overrides) is verified directly against WoW Forever `1.60.1.71542` game data with `100%` of automated compiler, integrity, styling, extractor, and `RuleAudit` checks passing (`0` violations across all 9 classes / 28 profiles): long-duration buffs stay strictly on `Y`/`H`/`B` & `Alt+1`–`Alt+6`, `T`/`G`/`V` obeys vertical-column icon alignment, major/defensive cooldowns never hide behind Shift while zero-CD spells stay inside shared Shift macros, `` ` `` / `` Shift+` `` icons stay separate and `?`-free, optional talents use fixed-icon macros (`0` silent empty direct-talent slots), and macros have zero redundant fallbacks.
- **Fleet build note:** This keybind repository targets WoW Forever DB2 build `1.60.1.71542` (whereas sibling Forever alert addons currently pin `1.60.1.70888`; future manifest bumps will align the fleet to a single Forever build).
- **Community-tested v1.0.1:** I do not currently have max-level WoW Forever characters for live in-game verification across every class. If you spot a live import quirk, missing rank, or tuning tweak on your main, please report it via [GitHub Issues](https://github.com/Nemreaper/Nem-WoW-Forever-Keybinds/issues) or [Nem's Nexus Discord](https://discord.gg/jCp23AmQ6P).

## More Nem projects

**WoW Addons** ([Nem's Nexus Discord](https://discord.gg/jCp23AmQ6P)):
- [Nem: DPS Alerts](https://github.com/Nemreaper/NemDpsAlerts) · [Nem: Tank Alerts](https://github.com/Nemreaper/NemTankAlerts) · [Nem: Healer Alerts](https://github.com/Nemreaper/NemHealerAlerts) · [Nem: Pet Alerts](https://github.com/Nemreaper/NemPetAlerts) · [Nem: UI Swap](https://github.com/Nemreaper/NemUISwap)

**WoW Tools & Guides:**
- [Nem WoW Keybinds (Retail)](https://github.com/Nemreaper/Nem-WoW-Keybinds) · [Nem WoW Forever Keybinds](https://github.com/Nemreaper/Nem-WoW-Forever-Keybinds) · [Nem Sim Coach](https://github.com/Nemreaper/Nem-Sim-Coach) · [Nem PvP Coach](https://github.com/Nemreaper/Nem-PvP-Coach) · [Nem: Blitz Caller](https://github.com/Nemreaper/Nem-Blitz-Caller)

**Editor Themes & Orca Plugins:**
- [Nem Obsidian for Orca](https://github.com/Nemreaper/Nem-Obsidian-Orca) · [Nem Obsidian for VS Code](https://github.com/Nemreaper/Nem-Obsidian-VSCode) · [Nem Voice for Orca](https://github.com/Nemreaper/Nem-Orca-Voice-Plugin)
