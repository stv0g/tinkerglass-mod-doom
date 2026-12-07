# tinkerglass-doom

Doom on the DJI Goggles 3, running on the goggles. [tinkerglass](https://github.com/tinkerglass-org/tinkerglass) starts it from the More menu, hides DJI's own interface, and puts the game on the video plane. You are wearing the machine that is drawing the level.

The engine is [doomgeneric](https://github.com/ozkl/doomgeneric), a Chocolate Doom port. It still draws the original 320×200. Those pixels are scaled five times and centered on the 1920×1080 panel, so the picture stays square and the bars stay black. Version 0.8.1. Compatible with tinkerglass 0.3.x releases and 0.3.0 previews. The original mod was played on Goggles 3 with firmware `01.00.1600`; the standalone release has not yet been validated on hardware.

You aim with your head. The goggles' IMU supplies yaw and pitch: turn to look sideways, tilt to look up and down. The stick walks and strafes, and pressing it is the use key. A short click opens a door or throws a switch. Hold it and the pause menu comes up, on the goggles, without taking them off. Back fires for as long as you hold it. The title screen can switch to stick controls: left and right turn, up and down walk. Strafe stays on the head scheme.

The shareware episode is part of the mod. Knee-Deep in the Dead starts without a separate download. This version is silent: the engine is built without music or sound effects. If you own a registered IWAD (`doom.wad`, Doom II, Plutonia or TNT), the tinkerglass app can take it in the IWAD slot and it replaces the shareware.

Inside tinkerglass the mod id is `maxde_doom`. The menu entry is **Doom**.

## Controls

Head is the default.

| | |
|---|---|
| Head | Aim. Yaw is taken from the moment you start or recenter, because the IMU drifts sideways. Pitch is gravity-referenced, so the horizon stays honest when you look up. |
| Stick | Up and down walk. Left and right strafe. |
| Back | Fire, held. |
| Stick click | A short click uses doors and switches. Holding it opens the pause menu. |

Stick mode turns with the stick instead, and does not strafe. Back still fires. The click still uses and, held, still pauses.

The title screen sets episode, skill, head or stick, and sensitivity (1–10). Pause is continue, recenter, controls, sensitivity, and quit. In either menu, OK confirms and Back steps up. Episode 1 is the one the shareware contains.

## Build and try

From a tinkerglass checkout, clone this repository into `mods-external` and build its standalone release:

```sh
git clone https://github.com/stv0g/tinkerglass-mod-doom.git mods-external/doom
./tg dev pack --dir=mods-external/doom
./tg dev push maxde_doom
```

The archive is `out/tinkerglass-mod.zip`. `dev push` installs into RAM; reboot or run `./tg dev push --undo` to restore the previous install. The build needs Node 24, pnpm and the Android NDK. It may warn about the size budget because the WAD is included.

## Install a release

Select the repository or release ZIP in the tinkerglass app, or use `tg mod plan` and `tg mod apply`. See the [marketplace instructions](https://github.com/stv0g/tinkerglass/blob/6df51d56263bd050396eed1b04d5a3affe6f17f9/docs/mods.md) for preview and confirmation. Remove the mod through the marketplace; uploaded IWAD data remains.

## Releases

CI packs the mod on branch pushes and pull requests. A `v` tag matching `mod.json` publishes an attested `tinkerglass-mod.zip`. Proxy announcements use the reusable workflow's default configuration. A failed announcement produces a workflow warning; the published release remains available. Both workflows pin the same marketplace platform revision; update both pins together when upgrading the SDK. The repository must have the `tinkerglass-mod` topic for announcements to be accepted.

## License

The [original mod](https://github.com/MaxDeavy/tinkerglass-doom) is by MaxDeavy. The engine under `engine/` is doomgeneric. Its file headers are GPL-2.0-or-later, and the license text is `LICENSE.doomgeneric`. The goggles UI it is linked with (`tg_ui`) is AGPL-3.0-or-later, so the combined program follows AGPL-3.0 section 13. The engine itself stays GPL-2.0-or-later. `doom1.wad` is id Software's shareware and is not under either license.

Two engine files are patched for the goggles. `g_game.c` adds the head's yaw to the player's facing angle. `r_main.c` shifts the horizon with pitch.
