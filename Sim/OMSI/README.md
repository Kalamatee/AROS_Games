# openOMSI for AROS

openOMSI 0.3.59 (https://openomsi.org), a bus simulator engine written in
Rust that runs the maps, vehicles and mods of OMSI 2, built with the AROS
Rust crosstool (configure --enable-rust). Target `sim-omsi`;
`sim-omsi-quick` rebuilds the game only. x86_64 is the target it has been
built for.

openOMSI has no content of its own: it needs an installed copy of OMSI 2.

## What is built

The game, the `openomsi` binary of the `omsi-app` crate, installed as
`Extras/Games/Sim/OMSI/openOMSI`. Left out:

* the desktop launcher (a web view program). A start without arguments
  shows the in-game menu instead, as `--menu` does elsewhere;
* the second renderer ("mX Graphics", the `*-mx` crates), whose graphics
  library has no backend for AROS. The wgpu renderer is the one used;
* mimalloc (it takes its memory from mmap): the C library's allocator is
  used.

## Running it

Start `openOMSI` from its drawer with a large stack (`Stack 8388608`).
When the OMSI 2 folder is not known yet, a requester asks for it; the folder
is remembered. `--root <folder>` or the `OMSI_ROOT` variable name it too.

Settings, logs and mods are kept in `.openomsi` below `$HOME`; without a
`HOME` variable that is the game's own drawer (`PROGDIR:.openomsi`).

## The AROS pieces

Windows, graphics and sound come from the crates in the contrib crate store
(`contrib/development/rust/crates`): `winit` on Intuition, `cpal` on
ahi.device, `rfd` as asl.library requesters, `ring`, `rustix`, `libc`.

openOMSI builds wgpu from its own fork of wgpu 29, named by commit in its
`Cargo.toml`. The mmakefile fetches that fork beside the game and
`wgpu-openomsi-aros.diff` gives it what the store's wgpu 30 has: the OpenGL
backend on gl.library's GLA contexts (`wgpu-hal/src/gles/aros.rs`), AROS
among the platforms with that backend, and the GLSL rules for Mesa's GL 3.3
contexts. The game's patch points `Cargo.toml` at this copy.

Three more crates are patched here, as the stores do not have them:

* `lua-src` 547.0.0: builds the bundled Lua 5.4 for AROS as plain ISO C;
* `filetime` 0.2.29: file times through `utimes()` (the store's 0.2.26 is
  too old for `unrar-rs`);
* `unrar-rs` 0.14.1: no group lookup by name.

`openOMSI-0.3.59-aros.diff` holds the changes to the game itself:

* `Cargo.toml`: the `*-mx` crates and their git dependency removed, wgpu
  taken from the local copy of the fork, `parking_lot` 0.12, `cpal` 0.16 and
  `rfd` 0.17 (the versions the stores have);
* the clipboard through `aros-gui-sys` (`omsi-app/src/aros_clipboard.rs`);
* a map's layer file read into memory instead of mapped (`omsi-map`);
* the local network address taken from the default route, there being no
  `getifaddrs()` (`omsi-net`);
* no process CPU time in the performance overlay.

The patches are regenerated with `sim-omsi-create-patch` and
`sim-omsi-wgpu-create-patch` (each writes `<archive>-aros-new.diff` here).

## State

The game builds, starts, reads its settings and asks for the OMSI 2 folder.
It has not been run with OMSI 2 content, so the renderer, sound and input
are untested on AROS.
