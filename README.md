# DMRealm package importer for Foundry VTT

Releases of the DMRealm module for Foundry VTT. It imports packages you export
from [DMRealm](https://dmrealm.com) (encounters, Site maps, weapon Items and
Game System documents) into a Foundry VTT World, after the GM reviews a
preview. This repository holds releases only; the source is not published here.

## Install

In Foundry VTT's setup screen, open **Add-on Modules → Install Module** and
paste this manifest link:

```
https://github.com/dmrealm/foundry-module-releases/releases/latest/download/module.json
```

Then enable **DMRealm package importer** in your World. As a GM, use
**Import DMRealm package** in the Scenes, Items or Actors directory with a ZIP
exported from DMRealm.

- **Foundry VTT:** version 14; checked on 14.371 (see [CHANGELOG.md](CHANGELOG.md)).
- **Game systems:** none needed for Scenes and Journals. Items and characters
  need the exact system release their package names: dnd5e 6.0.6 or 6.1.2,
  pf2e 8.7.2, sf2e 1.7.2 or ose 3.7.0.

What each version reads, and what is not verified, is in
[CHANGELOG.md](CHANGELOG.md). Help: <https://docs.dmrealm.com>.

## Reporting a problem

Open an issue in this repository with your Foundry VTT build, game system and
version, the module version, and what you saw. Don't attach a package that
holds content you may not share.

## Licence

Proprietary: free to install and use in your own Foundry VTT installations, not
to redistribute. See [LICENSE](LICENSE). Content you import keeps its own
licence and credits, which travel with each package.

Foundry VTT is a product of Foundry Gaming LLC. Game system names above are the
Foundry system ids (`dnd5e`, `pf2e`, `sf2e`, `ose`); the rules come from open
releases (SRD 5.2.1 under CC BY 4.0, ORC-licensed rules, and rules under the
Open Game License 1.0a). Dungeons & Dragons and D&D are trademarks of Wizards of
the Coast LLC; Pathfinder and Starfinder are trademarks of Paizo Inc. This module
is not made, endorsed, sponsored or verified by, or affiliated with, Foundry
Gaming LLC, Wizards of the Coast LLC, Paizo Inc. or Necrotic Gnome.
