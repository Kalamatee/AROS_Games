# Veloren for AROS

Veloren 0.18.0 (https://veloren.net), the voxel RPG written in Rust, built
with the AROS Rust crosstool (configure --enable-rust). Target `rpg-veloren`;
`rpg-veloren-quick` rebuilds the client only.

## What is built

The client, `veloren-voxygen`, with its built-in server for singleplayer
(`--no-default-features --features singleplayer,simd`): the AROS Rust std
has no sockets yet, so there is no multiplayer. Left out with the default
features: plug-ins (wasmtime), shaderc (the GLSL shaders go through naga's
GLSL front end instead), egui, Discord and hot reloading. The game data goes
to `assets/` next to the program, and the user data to `userdata/`.

## The AROS pieces

The crates that need AROS code live in the contrib crate store
(`contrib/development/rust/crates`), each fetched from crates.io and patched
(see `contrib/development/rust/README.md`):

* `winit` 0.30.13: the Intuition backend (shared with alacritty), with
  relative mouse reports (IDCMP_DELTAMOVE) for a grabbed pointer.
* `raw-window-handle` 0.6.2: the `Aros` window and display handles.
* `wgpu` 27.0.1, `wgpu-core` 27.0.3, `wgpu-core-deps-windows-linux-android`
  27.0.0: AROS among the platforms with the OpenGL backend (and no Vulkan).
* `wgpu-hal` 27.0.4: an OpenGL backend on gl.library's GLA contexts
  (`src/gles/aros.rs`, modelled on the WGL one): a core profile context is
  created on the first surface's window and follows it; presentation blits
  into the window's back buffer and swaps. It also uses the GL 3.x
  extensions Mesa's softpipe has (ARB_draw_buffers_blend,
  ARB_texture_storage, ARB_shader_storage_buffer_object) and sets texture
  bindings after linking when the shaders cannot carry them (GLSL < 4.20).
* `naga` 27.0.3: storage buffers and std430 in GLSL 3.30 through
  GL_ARB_shader_storage_buffer_object (the sprite shaders need them).
* `cpal` 0.16.0: a host playing through ahi.device (`src/host/aros`).
* `filetime`, `window_clipboard`, `copypasta`, `open`: AROS implementations
  or fallbacks; `libloading`, `socket2` 0.5, `ring`, `quinn-udp`, `kiddo`,
  `stacker`, `atomicwrites`: AROS in their platform lists, or the portable
  code paths; `libsqlite3-sys`: the sqlite fixes OpenMW needed (GLOBAL macro,
  `Volume:` paths) and no WAL, mmap or extension loading.

The glue crates `aros-gui-sys` and `aros-ahi-sys` come from
`tools/crosstools/rust/crates`. gl.library takes `GLA_ContextProfile` /
`GLA_ContextMajorVersion` / `GLA_ContextMinorVersion` for core profile
contexts.

`veloren-0.18.0-aros.diff` makes shaderc optional, picks wgpu's OpenGL
backend on AROS, leaves Mumble (shared memory) out, and drops the nightly
features the stable cross rustc (with `RUSTC_BOOTSTRAP`) no longer takes:
hashbrown's specialization and vek's portable SIMD. It also orders one
borrow in `common/src/slowjob.rs` for the stable drop checker.

## Running

The icon sets a 10 MB stack. The user data goes to `userdata/` in the game
drawer, or to `T:Veloren` when the drawer is read-only (the Live CD). The
interface is scaled for 1920x1080; on small screens the text gets tiny.

## Status

The title screen renders (QEMU, Mesa softpipe, GL 3.3 core). Singleplayer
is being brought up; there is no multiplayer (no sockets in the AROS Rust
std yet).
