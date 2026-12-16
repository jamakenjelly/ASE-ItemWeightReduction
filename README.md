# ASE-ItemWeightReduction

Reduces item carry weight by a configurable percentage, globally or per item class, applied when items are created.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `Enabled`: Enables the plugin.
- `WeightReducedByPercent`: Weight reduction applied to every item, everywhere, all the time - old items already in a save, newly crafted/looted/spawned/admin- given items, armor and saddles whose weight scales with quality, all of it. 0 = no...

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/ItemWeightReduction/` and run `plugins.load ItemWeightReduction` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
