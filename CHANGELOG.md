# Changelog

DMRealm package importer for Foundry VTT. Each version is published as a GitHub
release in `dmrealm/foundry-module-releases`, with its `module.json` and ZIP.

## 0.1.0

First release. Declared for Foundry VTT 14; checked on Foundry VTT 14.371 only.

Imports packages exported from DMRealm, each after the GM reviews a preview:

- **Encounters** (Encounter package 1 and 2): a Scene with its grid, hidden
  tokens and, from version 2, the board's background image.
- **Site maps** (Site package 1 to 8): Scenes with walls and doors, floors as
  Levels, lights with cones and animations, map images as Tiles, map pins as
  Notes linked to plain text Journals, and ambient sounds with their credits.
  Version 8 builds one complete Scene.
- **Reviewed Site updates:** a newer version 8 package of a Site this World
  imported opens a review; only what the active GM confirms is applied. Fog,
  combat, hit points, door states and playback are never written.
- **Weapon Items** (Item bundle 1) for dnd5e 6.0.6 or 6.1.2.
- **Game System documents** (System documents 1): items, spells and characters
  for pf2e 8.7.2, sf2e 1.7.2, dnd5e 6.1.2 (linked to dnd5e's own compendium)
  and ose 3.7.0, each only into a World on that exact system release. An ose
  import also keeps the Open Game License in a Journal every player can read.

Imported documents are created hidden from players (ownership None) and are
never updated or deleted by the module afterwards. Foundry still sends them to
players' browsers; each preview says so.

Not verified: other Foundry VTT builds, audio by ear, the system-documents
dialogs for pf2e and sf2e, and the checks the qualification record lists as
open for dnd5e characters (for example level-down, multiclass casters and
pact magic).
