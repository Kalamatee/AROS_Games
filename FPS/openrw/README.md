# OpenRW

[OpenRW](https://github.com/rwengine/openrw) is an open source
implementation of the RenderWare based engine of Grand Theft Auto III. This
directory holds the AROS port: the `mmakefile.src` that fetches and builds it,
and the AROS patch.

Upstream has no releases, so a revision of its `main` branch is pinned in
`mmakefile.src`. Only the game (`rwgame`) is built.

## Building

    make fps-openrw

The game is installed in `Extras/Games/Fps/OpenRW`.

SDL2, OpenAL, FFmpeg, Boost and GLM come from the AROS SDK. Bullet (single
precision) and Dear ImGui are fetched and built privately by this port.

## Game data

The port contains no game data. OpenRW needs the files of an installed copy
of the original Windows release of Grand Theft Auto III (the `data`, `models`,
`audio`, `anim`, `TEXT`, `txd`, `movies` ... directories).

Either copy them into the game's drawer, beside `rwgame`, or keep them
elsewhere and name the place in `openrw.ini` (see below).

## Configuration

On AROS everything is kept in the game's drawer (`PROGDIR:`):

* `openrw.ini` - optional. Without it the defaults are used and the game data
  is looked for in the drawer itself. Example:

      [game]
      path=Work:Games/GTA3
      language=american

      [window]
      width=1024
      height=768
      fullscreen=1

* `GTA3 User Files` - save games.

`rwgame --help` lists the command line options, which override the file.

## Status

Builds for x86_64 and riscv64. Runs on riscv64 (NVK/zink)
with the data of the Windows 1.0 release.

## Known limitations

These are upstream's, not the port's:

* The "Options" entry of the menus does nothing: OpenRW has no options menu
  (the handler is an unimplemented stub). Resolution, fullscreen, language,
  HUD scale and mouse inversion are set in `openrw.ini` or on the command line.
* The engine is incomplete: not every mission script opcode, vehicle or
  gameplay system of the original game is implemented.
