# Serious Sam Classic

[SeriousSamClassic-VK](https://github.com/tx00100xt/SeriousSamClassic-VK) is
the open source Serious Engine with the game code of Serious Sam: The First
Encounter and Serious Sam: The Second Encounter. This directory holds the
AROS port: the `mmakefile.src` that fetches and builds release 1.10.7, and
the AROS patch.

## Building

    make fps-serioussam

builds both games; `fps-serioussam-tfe` and `fps-serioussam-tse` build one.
They are installed side by side:

    Extras/Games/Fps/SeriousSam/TFE/Bin/SeriousSam    The First Encounter
    Extras/Games/Fps/SeriousSam/TSE/Bin/SeriousSam    The Second Encounter

SDL2, Ogg Vorbis, zlib and Mesa come from the AROS SDK. `ecc`, the entity
class compiler that generates the game logic sources, is part of the source
and is built for the host first (it needs bison and flex).

Upstream builds the engine, the game logic, the entities and the shaders as
shared objects. AROS has none, so they are static libraries linked into the
one executable, which finds entity classes and shaders by name in a table
generated at build time.

## Game data

The port contains no game data, apart from `SE1_10b.gro`, the small archive
of fixes that upstream distributes with the source. Each game needs the files
of an installed copy of the original game, copied into its drawer (`TFE` or
`TSE`, the parent of `Bin`):

* The First Encounter: the `*.gro` files (`1_00_music.gro`, `1_00c.gro` or
  `1_00_a.gro`, ...) and the `Levels`, `Help`, `Demos`, `Data`, `Scripts`,
  `Controls`, `Players` ... directories.
* The Second Encounter: the `*.gro` files (`SE1_00.gro`, `SE1_00_Levels.gro`,
  `SE1_00_Music.gro`, ...) and the `Help`, `Demos`, `Data`, `Scripts`,
  `Controls`, `Players` ... directories.

The `Bin` directory of the original game (Windows programs and DLLs) is not
needed.

## Configuration

On AROS everything is kept in the game's drawer: settings
(`Scripts/PersistentSymbols.ini`), player profiles, save games, screenshots
and the log (`SeriousSam.log`).

## Status

Builds for x86_64. The First Encounter runs with the data of the original
1.00 release: menus, demo playback, a new single player game, quick save.
The Second Encounter starts, and has not been run with its data.

## Limitations of the port

* Only the OpenGL renderer is built. The Vulkan renderer needs Vulkan
  support in SDL2, which the AROS SDL2 does not have.
* The dedicated server and the MakeFONT and TEXConv tools are not built.
* Network games need a running TCP/IP stack; without one the network menus
  report that the network is not available. Network play has not been
  tested.
* Mods that come with game libraries of their own cannot be loaded.
