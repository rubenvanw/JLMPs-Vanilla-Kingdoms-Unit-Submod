# JLMP's Vanilla Kingdoms – Unit Submod

A submod for **Medieval II: Total War – Kingdoms** that adds new units to **JLMP's Vanilla Kingdoms 2023**.

The game allows at most 500 units. To make room for the new ones, I removed some duplicate or rarely used units. In the newest version I took more liberty in removing units.

- **Original mod:** [JLMP's Vanilla Kingdoms on ModDB](https://www.moddb.com/mods/jlmps-vanilla-kingdoms-2022)
- **This submod:** [Unit Submod on ModDB](https://www.moddb.com/mods/unit-submod-jlmps-vanilla-kingdoms)

![The new units of the submod, shown with their unit info cards](images/readme_header.jpg)

## Contents

- [Installation](#installation)
- [Campaigns](#campaigns)
- [New units](#new-units)
- [Removed units](#removed-units)
- [Stat changes](#stat-changes)
- [Visual changes](#visual-changes)
- [Recruitment changes](#recruitment-changes)
- [Campaign start changes](#campaign-start-changes)

## Installation

1. Download and install JLMP's Vanilla Kingdoms 2023.
2. Download this submod.
3. Copy this submod's `data` folder into the Vanilla Kingdoms mod folder (`mods/vanilla_kingdoms_2023`) and overwrite the existing files.
4. Start a new campaign. Saves from before the install may not load, because some units were removed.

## Campaigns

- **1236 campaign** (the main Vanilla Kingdoms campaign): fully supported and tested.
- **1200 campaign** (`Grand_Campaign_Alt`): updated for this submod's unit changes, so it no longer uses removed units in its starting armies, mercenaries and scripts. **I have not tested this campaign in game.** If you run into problems, please report them.

## New units

| Faction | New units |
|---|---|
| Antioch | Dismounted Hospitaller Knights |
| Byzantium | Menaulatoi |
| Crusader States | Templar Zweihander, Dismounted Templar Knights |
| Denmark | Dismounted War Clerics |
| France | Dismounted Gendarmes |
| Holy Roman Empire | Dismounted Gothic Knights |
| Hungary | Hungarian Swordsmen |
| Ireland | Fianna |
| Milan | Milanese Heavy Infantry |
| Mongols | Mongol Swordsmen, Mongol Heavy Swordsmen |
| Moors | Moorish Guard |
| Norway | Dismounted War Clerics, Gotland Huscarls |
| Novgorod | Dismounted Tsars Guard |
| Poland | Dismounted Noble Knights, Foot Polish Noble Swordsmen |
| Portugal | Foot Knights of Santiago |
| Russia | Dismounted Tsars Guard |
| Scotland | Highland Spearmen |
| Sicily | Norman Axemen |
| Spain | Foot Knights of Santiago |
| Teutonic Order | Foot Ritterbrüder Zweihander |
| Timurids | Mongol Swordsmen, Mongol Heavy Swordsmen |
| Wales | Gwynedd Swordsmen |

## Removed units

| Removed unit | Replaced by |
|---|---|
| Hobilars (England) | Border Horse |
| Svenner (Denmark, Norway) | – |
| Highland Rabble (Scotland) | Peasants |
| Heavy Pike Militia (Scotland) | Noble Pikemen |
| Arbalests (Russia) | – |
| Bill Militia (England) | Billmen |
| Heavy Bill Militia (England) | Heavy Billmen |
| Carroccio Standards (Milan, Venice) | – |
| Ostmen Raiders (Ireland) | Fianna |
| Flagellants | – |
| Alamanoi | – |
| Native Mercenaries | – |
| Duplicates of Welsh Longbowmen and Welsh Spearmen | The mercenary versions are kept |

## Stat changes

- **Canons of the Holy Sepulcher:** soldier count doubled (24 → 48)
- **Armoured Swordsmen:** armour 8 → 9
- **Gotland Footmen:** armour 5 → 6
- **Hashishim and Battlefield Assassins:** have 2 hit points again
- **Pavise Spearmen (Hungary):** armour 5 → 4 (now leather), cost 550 → 500
- **Hussars:** armour 3 → 4
- **Meirionnydd Spearmen:** armour 3 → 4, cost 540 → 570
- **Billmen and Heavy Billmen:** free upkeep, like the militia units they replace

## Visual changes

- **Norman Knights and Dismounted Norman Knights:** keep the same look when their armour is upgraded (the non-upgraded look is cooler, in my opinion)
- **Dismounted Latinkon:** new visual upgrade
- **Battlefield Assassins:** new visual upgrade
- **Meirionnydd Spearmen:** changed the first visual upgrade and added a second one
- **Pavise Spearmen (Hungary):** new model
- **Norman Axemen:** new unit card
- **Gotland Footmen:** fixed their weapons
- **Timurid Mongol Swordsmen and Mongol Heavy Swordsmen:** Timurid armour, Timurid shields and their own unit and info cards
- **Unit info cards:** every new unit, and the Scottish Peasants, has a new info card (the large picture in the unit info panel). They are made from in-game screenshots with the base mod's frame, so they match the Vanilla Kingdoms cards.

## Recruitment changes

### France
- Added the missing Dismounted Chivalric Knights to the buildings that recruit them
- Added the missing Dismounted French Archers to the buildings that recruit them
- Lancers no longer need the Matchlock event
- Chivalric Knights are no longer lost after the Pike and Shot event
- French Dismounted Chivalric Knights changed to Dismounted Noble Knights

### Other factions
- **Scotland** recruits Peasants instead of Highland Rabble
- **England:** cities recruit Billmen and Heavy Billmen instead of the bill militia units
- **Norway:** fixed recruitment of Gotland Footmen. Gotland Huscarls are recruited outside Scandinavia.
- **Timurids** recruit Mongol Swordsmen and Mongol Heavy Swordsmen at the same castle barracks levels as the Mongols
- **Castle armoury:** every faction except the Aztecs can now build it. Milan, the Papal States, Poland, Russia, Novgorod, Lithuania, the Mongols and the Timurids couldn't before.
- **Rebels** can now field Chivalric Knights
- **Mercenaries:** Alamanoi and Native Mercenaries were removed from the mercenary pools

## Campaign start changes

- Starting armies and rebels use Border Horse instead of Hobilars
- Starting armies and rebels use Highlanders instead of Highland Rabble
- Byzantine starting armies use Byzantine Infantry instead of Menaulatoi
