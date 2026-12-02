# KeeperFX

KeeperFX is the open source remake and fan expansion of Bullfrog's Dungeon Keeper. This directory supplies the integration maintained in AROS Ports.

The [AROS MetaMake recipe](mmakefile.src) fetches the upstream 1.4.0 release source, applies the AROS patch and installs the game under `$(AROS_CONTRIB)/Games/Strategy/KeeperFX`. Build it with `make ports-game-keeperfx`.

## Game data

The recipe builds the executable and installs the configuration, campaign and level files that live in the KeeperFX source tree. The rest of the game data is not supplied and has to be added to the installed directory:

1. Unpack the official KeeperFX 1.4.0 package (`keeperfx_1_4_0_complete.7z` from the KeeperFX releases page) over the directory. It brings the `data`, `ldata`, `sound`, `music` and remaining `campgns`, `levels` and `fxdata` files. The Windows programs and DLLs in it are not needed.
2. Copy the 16 files KeeperFX needs from an original Dungeon Keeper installation (retail CD, GOG or EA copy) into the `data` and `sound` directories. They are listed in `docs/files_required_from_original_dk.txt` in the KeeperFX source. The `keeperNN.ogg` music files of the original game, if it has them, go into `music`.

Settings, saved games, high scores, screenshots and `keeperfx.log` are written next to the executable, as on other platforms; the game always works from its own directory, wherever it is started from. When that directory cannot be written to (the game is on a CD or another read-only volume) those files go to `T:KeeperFX` instead, where they last until the next boot.

To have the build install that data as well, put the completed data set (steps 1 and 2 applied to a directory of its own) somewhere and name it in `KEEPERFX_DATADIR`, in the environment or on the make command line: `make ports-game-keeperfx KEEPERFX_DATADIR=/path/to/data`. Everything in it except the Windows programs and `keeperfx.cfg` is copied over the installed game. Keep in mind that the original Dungeon Keeper files are not redistributable, so a tree built this way should not be published.

## What differs on AROS

- Scripts run on Lua 5.1.5 instead of LuaJIT, which has no AROS port. The patch in [lua-5.1.5-aros.diff](lua-5.1.5-aros.diff) adds the LuaJIT extensions the game and its scripts use. A map or mod script that needs LuaJIT's `ffi` or `jit` libraries will not run.
- The libraries upstream ships as prebuilt binaries (enet6, libspng, minizip, centijson, astronomy) are fetched as source and linked statically; they are private to this port and are not installed in the SDK. SDL2_net is the exception: it is built by `contrib/SDL2/SDL2_net` and installed in the SDK with the other SDL2 libraries.
- Automatic router port forwarding (UPnP, NAT-PMP) is not available. To host a game from behind a NAT router, forward the game's UDP port by hand.
- Multiplayer needs a running TCP/IP stack. Without one the game still starts and single player is unaffected; the network library just reports that it cannot initialise.
- All network traffic is handled by the game's main task, because a `bsdsocket.library` socket belongs to the task that created it. Connecting to the online lobby therefore pauses the menu for a moment instead of running in the background.
- The crash handler logs the signal but cannot print a stack trace.
- All sound goes through OpenAL. Upstream 1.4.0 plays sound effects through OpenAL, music and one-off samples through SDL2_mixer and the sound of the videos through an SDL audio device of its own. On AROS each of those would be a separate claim on the sound card, and AHI's Music unit, which both the OpenAL and the SDL2 ports play through, serves one client at a time. The patch adds `src/aros_audio.cpp`, which provides the SDL2_mixer calls the game uses on top of the OpenAL device of the sound effects, so the game is a single AHI client. SDL2_mixer is not linked. Music has to be Ogg Vorbis (the stock music is); MP3 tracks of a custom campaign will not play.
