# Shooter

A side-scrolling space shooter for Java ME, written in 2006 by
[Muhammad Rehan Saeed](https://github.com/RehanSaeed) as a university project.
The original repository is [RehanSaeed/Shooter](https://github.com/RehanSaeed/Shooter);
this fork keeps the game playable on modern J2ME emulators and packages it as a
proper MIDlet.

![sprite](MobileGame/src/res/CombinedImage.png)

## Play

Ready-to-run packages are checked in at
[`MobileGame/dist/Shooter.jar`](MobileGame/dist/Shooter.jar) with its descriptor
at [`MobileGame/dist/Shooter.jad`](MobileGame/dist/Shooter.jad). The same files
are attached to the [v0.1.0 release](https://github.com/gausszhou/Shooter/releases/tag/v0.1.0).

- **Defend Earth II** from the Evil Ruler Zikron and his minions across four
  stages: *The Beginning*, *The Beginning 2*, *The Return*, and *The Revisit*.
- **Target devices:** 240×320 colour feature phones with **CLDC 1.1 / MIDP 2.0**.
- **Emulators:** runs on KEmulator, freej2me, J2ME-Loader, and the browser
  emulator used by this project's parent repository.

### Controls

| Key | Action |
| --- | --- |
| Directional pad | Move the ship (left, right, up, down) |
| FIRE / center | Fire bullets |
| GAME_A | Move up-left |
| GAME_B | Move up-right |
| GAME_C | Fire the ultimate weapon |
| GAME_D | Fire the charged beam |
| Left soft key | End the current game and return to the main menu |
| Any key / pointer | Dismiss the splash screen |

Menu screens use the standard MIDlet soft-key commands (`Select`, `Exit`,
`Back`, and so on). The original Settings screen lists *Difficulty* and
*Controls*, but both entries only log "not implemented yet" in the source and
do not change the game.

## Build

The project is a NetBeans Mobility project; `MobileGame/build.xml` and
`MobileGame/nbproject/` are kept for reference. The checked-in JAR is compiled
against the CLDC 1.1 / MIDP 2.0 APIs with a JDK 17 toolchain:

```sh
KEMULATOR_API=$HOME/.local/opt/kemulator/uei   # any MIDP 2.0 API jars work
javac --release 8 -encoding UTF-8 -nowarn \
  -cp "$KEMULATOR_API/cldc11.jar:$KEMULATOR_API/midp21.jar" \
  -d build/classes MobileGame/src/*.java
```

After compilation the class-file major version is lowered from 52 to **48**
(Java 4) so that the game also loads in older emulators such as KEmulator,
which reject newer class versions. Resources are packed under `res/` at the
JAR root (the source loads them as `/res/...`), and the JAD records the JAR
size. The game code is unchanged; the MIDlet class name remains `MyGame`.

## v0.1.0

- Rebranded the user-visible metadata from `MyGame` / `MobileGame` / `Vendor`
  to **Shooter**, with vendor *Muhammad Rehan Saeed* and version **0.1.0**.
- Added a 48×48 game icon (`MobileGame/src/res/icon.png`), referenced by
  `MIDlet-1` and `MIDlet-Icon`.
- Rebuilt `MobileGame/dist/Shooter.jar` / `Shooter.jad` with class-file major
  version 48 and refreshed the README, including accurate controls.
- Removed committed NetBeans build output (`MobileGame/build/`), old
  `MobileGame.jar` / `MobileGame.jad` artifacts, and `Thumbs.db` files; build
  output is now ignored.

## License

[MIT](LICENSE) © Muhammad Rehan Saeed. The game, its artwork, and the
`Original Images/` source assets come from the original repository.
