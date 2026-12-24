# MarioKart7-X360

*English | [Português](LEIAME.md)*

An unofficial, native Xbox 360 port of **Mario Kart 7** (Nintendo 3DS), **in development**.

It isn't a 3DS emulator. The game is translated from your own copy into a native `.xex` that runs directly on the Xbox 360, with the console's own graphics, sound and controller. Both 3DS screens are shown side by side on the TV. Base version: the European release with the official 1.2 update.

**Status:** it already plays well on a real Xbox 360, close to 60 fps during races. Two of us have also played two full tracks together over the internet, each on our own console. I'm still testing the rest of the game. For now this page only shows the project: there is no code or download here yet.

**No game data is or will be included:** no ROM, no game files, no keys and no Nintendo assets. You need your own copy of the game. Please don't ask me for ROMs.

## Screenshots

| | |
|---|---|
| ![Main menu](screenshots/01-main-menu.jpg) | ![Maka Wuhu](screenshots/02-maka-wuhu.jpg) |
| ![Maple Treeway](screenshots/03-maple-treeway.jpg) | ![Mushroom Gorge](screenshots/04-mushroom-gorge.jpg) |
| ![DK Pass](screenshots/05-dk-pass.jpg) | ![Balloon Battle](screenshots/06-balloon-battle.jpg) |

*The Xbox 360 build running at 720p in the Xenia emulator.*

## Features

- Up to 720p, adjusted automatically to keep the game smooth
- 9 languages, including Brazilian Portuguese
- Multiplayer between consoles, at home or over the internet (made for 2 to 8 players; tested with 2 on real consoles)

## Controls

- A = accelerate, B = brake, RB/RT = drift, LT = item, left stick = steer, Start = pause.
- R3 swaps the screens. Hold LB for touch: the right stick moves the cursor and A taps.
- Hold for 2 seconds: Back + X changes the resolution, Back + Start quits. Hold Back + Y to change the language.

## Multiplayer

Choose **Local Multiplayer** in the game, even over the internet. At home there is nothing to set up. Over the internet, the player who creates the group opens UDP port 47340, and the others put that player's public IP in `mk7_online.txt`. Everyone needs the same version.

## Found a bug?

Please open an [issue](../../issues) and tell me what you were doing. The `mk7.log` file next to `default.xex` helps a lot. If you played online, delete the lines that start with `online:` first, because they contain IP addresses.

## Credits

- [Clockwork](https://github.com/watchmakerers/clockwork) by watchmakerers (MIT): the recompiler and runtime this port is built on
- [New Super Mario Bros. 2 Recompiled](https://github.com/Okxmir/new-super-mario-bros-2-recompiled) and [Luigi's Mansion 2 Recompiled](https://github.com/Okxmir/luigis-mansion-2-recompiled) by Okxmir (MIT)
- Project Dark Moon by ILIuIcIaI (MIT)
- [citra_system_archives](https://github.com/B3n30/citra_system_archives) by B3n30 (GPL-2.0): used on the PC when building the port
- [3dbrew](https://www.3dbrew.org) for the file format documentation

Mario Kart 7, Mario and Nintendo 3DS are trademarks of Nintendo. This is an unofficial fan project, not affiliated with or endorsed by Nintendo.
