# WWE '13 Recomp v1.7

## New
- **Linux: the native renderer.** v1.6's fast native renderer now runs on Linux too (Vulkan). Open the
  `Linux-x86_64` folder and start `wwe13-launcher`. On the launcher's **Settings** page, **Graphics API** offers
  **Automatic (experimental)**, **Vulkan (experimental)** and **Emulated (Xenos)**. DirectX is Windows only.
- **120 fps mode (EXPERIMENTAL).** The launcher's **Frame rate** row has a new **120 (exp.)** choice: matches and menus run at
  120 frames per second, entrances and cutscenes at 60 (instead of 30). Game speed stays the same.
  It needs a 120 Hz (or faster) screen and a strong PC, and works with the native renderers only
  (Vulkan, DirectX 12, DirectX 11), not with Emulated. Vertical sync is turned off in this mode. If your
  screen or PC can't actually show 120 (for example a 60 Hz screen), the game notices within about half
  a minute and switches back to 60 so it keeps its normal speed. It tries 120 again at the next match;
  after two switch-backs it stays at 60 for the rest of the session. It is marked
  experimental because it is new and not yet tested on many PCs: if something looks or feels wrong,
  choose **Classic** and please report it.

## Fixed
- **Custom music is back.** MP3, WAV, FLAC and OGG files in the `music` folder show up again in the
  entrance editor under **User Playlist** (they were missing in v1.6). (#78)
- **Left Shift and Control work in game again.** In v1.6 they did nothing, so the keyboard's
  Left Trigger (Shift) and Right Bumper (Control) were dead. (#78)
- **Stretch to fill works again** with the native renderers: wide screens are filled instead of
  showing black bars. (#79)

## Known issues
- The native renderers and the 120 fps mode are still **experimental**. If a scene looks wrong or the game crashes, choose
  **Emulated (Xenos)** in Settings and please report it.
- The computer opponent still kicks out of pins at the count of 1 or not at all; a fix is in progress.
- 120 fps was tested on an NVIDIA graphics card; reports from AMD and Intel are welcome.

## Notes
- Requires the **Microsoft Visual C++ Redistributable 2015-2022 (x64)** on Windows.
- If you have v1.4, v1.5 or v1.6, the launcher offers this update by itself. Otherwise copy your
  `userdata` folder into the new folder to keep your saves, settings and DLC.
- Same game files as before: WWE '13 Xbox 360 game files with title update 2.0.1.0.
- Thanks to **iMrBurn** for the native renderers and the WWE '13 fork, to **Kaiko** for the DirectX 11
  backend, and to the re:Blue, plume and XenosRecomp projects. See `THIRD_PARTY.md`.

## Source code
- The full source of this release is the `v1.7.0` tag of this repository, GPL-3.0. It is built on
  **iMrBurn**'s WWE '13 fork.


# WWE '13 Recomp v1.6

A joint release with iMrBurn's WWE '13 fork: his native renderers come to the main release.

## New
- **Native renderers (EXPERIMENTAL).** The game can now draw its picture directly with your graphics
  card's own API instead of emulating the Xbox 360 graphics chip. Choose it on the launcher's
  **Settings** page under **Graphics API**:
  - **Automatic (experimental)** - the default: Vulkan, then DirectX 12, then DirectX 11, whichever
    your PC can run.
  - **Vulkan (experimental)**, **DirectX 12 (experimental)**, **DirectX 11 (experimental)** - one
    renderer only.
  - **Emulated (Xenos)** - the renderer of v1.5 and earlier.

  The native renderers are much faster on weak graphics: on an Intel UHD 630 at 720p, matches run at
  60 frames per second with Vulkan or DirectX 12 and about 55 with DirectX 11. They are marked **experimental** because they are new: some scenes may
  still look wrong or crash. If that happens, choose **Emulated (Xenos)** and please report it.
- **Performance presets.** The launcher's **Settings** page has a **Performance preset** row that sets
  resolution and frame rate in one click: **Steady 30** (720p, 30 everywhere), **Light** (540p),
  **Balanced** (720p), **Sharp** (1080p) and **Best** (1440p). **30 Locked** and **60 Everywhere** now
  work with the native renderers too.
- **Smoother first play.** The game now pre-builds its graphics pipelines while it starts, so the
  first matches after installing no longer stutter while shaders are prepared.
- **QUIT in the main menu.** The main menu's shop entry is now **QUIT** and closes the game.
- Built on the newer ReXGlue SDK 0.10.

## Fixed
- **Green patches in entrances.** Small reflection maps the game uses during entrances were refused by
  the native renderers and drawn as a green placeholder; they now load like other textures.
- **Entrance crash with the native renderer.** A crash during some entrances is avoided: the game's
  worker threads wait only when they would reuse memory the renderer is still reading.
- **Matches held below 60 fps.** The game paused about 10 ms every frame inside a leftover Xbox-emulator
  workaround (music-player check); that pause is gone, so slower PCs reach 60 in matches.
- **DirectX 12 on PCs with two graphics cards.** DirectX 12 now uses the graphics card chosen in the
  launcher. Before, on a PC with two cards from the same maker (for example Intel integrated graphics
  plus an Intel Arc card), it could pick the other one.

## Known issues
- The native renderers are **experimental** (see above). Emulated (Xenos) stays available.
- The computer opponent still kicks out of pins at the count of 1 or not at all; a fix is in progress.
- The native renderers are Windows only for now. Linux players can keep using v1.5.

## Notes
- Requires the **Microsoft Visual C++ Redistributable 2015-2022 (x64)**. Most PCs already have it; if
  the game says `MSVCP140.dll` or `VCRUNTIME140.dll` is missing, install it from Microsoft's website.
- If you have v1.4 or v1.5, the launcher offers this update by itself. Otherwise copy your `userdata`
  folder into the new folder to keep your saves, settings and DLC.
- Same game files as before: WWE '13 Xbox 360 game files with title update 2.0.1.0.
- Thanks to **iMrBurn** for the native renderers and the WWE '13 fork, to **Kaiko** for the DirectX 11
  backend, and to the re:Blue, plume and XenosRecomp projects. See `THIRD_PARTY.md`.

# WWE '13 Recomp v1.5

## New
- **Game language (GitHub #29).** The launcher's **Settings** page has a **Language** box, so you can
  play in another language than your system's.
- **Your PC stays awake while you play (GitHub #44).** Windows no longer goes to sleep or turns the
  screen off in the middle of a match. It sleeps normally again once the game is closed.
- **A warning instead of a silent close at start-up (GitHub #1, #6, #34, #39).** If the game closes
  during its first 90 seconds, the launcher comes back with a message and a **Save a Bug Report**
  button. On Intel graphics it also suggests updating the graphics driver. This does not fix the
  Intel start-up crash yet, but the bug report helps us find it, so please attach it to your issue.
- **Created arenas (GitHub #28).** The launcher explains when creations such as arenas are not
  listed in your save.
- The launcher minimises as soon as the game starts. The **Play** page reminds you that **Alt+F4**
  quits the game and **F11** switches between fullscreen and windowed (GitHub #43).

## Fixed
- **Closing the game always ends it.** After Alt+F4 or the window's X, the game now always closes
  within a few seconds instead of sometimes staying open in the background.
- **Crash reports are kept (GitHub #31).** A crash report could be overwritten by later log output;
  it is now kept, and **Save a Bug Report** always includes the newest freeze and exit reports.
- **Create-a-Wrestler (GitHub #31).** An extra safety net when the game runs low on memory while
  saving a heavily edited wrestler, and more details in the bug report if it still happens.

## Notes
- If you have v1.4, the launcher offers this update by itself. Otherwise copy your `userdata` folder
  into the new folder to keep your saves, settings and DLC.
- Same requirements as before: WWE '13 Xbox 360 game files with title update 2.0.1.0, a 64-bit CPU
  with AVX2, and a graphics card with up-to-date Vulkan drivers.


# WWE '13 Recomp v1.4

## New
- **The launcher can update itself.** When a new version is out, the launcher shows a banner with
  what's new and an **Update** button. The download is checked before anything is replaced, only the
  program files are updated (your saves, settings, game files, music and DLC are never touched), and
  your old version is backed up so it can be restored if something goes wrong. You can turn the check
  off on the **Settings** page. This works from v1.4 onwards, so this is the last version you need to
  download by hand.
- **Freeze reports (GitHub #21, #25).** If the picture freezes (even when the sound keeps playing),
  just close the game window as usual. The game then writes a small report (`wwe13-exit-...txt`,
  or `wwe13-freeze-...txt` if the game stopped drawing completely) into the `logs` folder, and the
  launcher's bug report includes it. Please attach that bug report to your GitHub issue: it shows
  exactly which part of the game got stuck. It costs no performance while you play.

## Fixed
- **Creations, logos and custom wrestlers no longer crash the game (GitHub #12, #17, #18, #23).**
  The game uses a small picture decoder for logos, letters and custom-character images, and one part
  of it was not converted correctly, so every picture failed to load and the clean-up afterwards
  could close the game. This caused crashes when using **Lettering** in the Paint Tool (v1.3 only
  hid the most common case), and when starting a match or loading saves with imported custom
  wrestlers. Pictures now load the way they do on the console.

## Notes
- Saves, settings and DLC from earlier releases carry over: copy your `userdata` folder into the
  new folder.
- Same requirements as before: WWE '13 Xbox 360 game files with title update 2.0.1.0, a 64-bit CPU
  with AVX2, and a graphics card with up-to-date Vulkan drivers.

# WWE '13 Recomp v1.3

## New
- **The launcher shows its version.** The bottom-left corner of the side panel and the window title
  now show the release version and build, so you can tell at a glance which version you are running.

## Fixed
- **Paint Tool logos no longer close the game when you open Lettering (GitHub #17, #18).** Choosing
  **Lettering** while making a logo could end the game. It now opens normally and letters can be
  placed as expected.
- **You can type capital letters with your PC keyboard in the game's text entry (GitHub #19).**
  While the on-screen keyboard was open, **Shift** and **Caps Lock** had no effect and everything
  came out lower case. Both now work.
- **Starting the game twice by accident no longer runs two copies (GitHub #6).** If you press
  **Play** again while the game is still loading, the launcher now says **WWE '13 is already
  running** instead of starting a second copy that fights over the graphics card.
- **Some community save packs should no longer crash right after loading (GitHub #12).** Custom
  wrestlers and arenas imported from certain save packs could close the game a moment after loading.
  This should now be fixed. If it still happens to you, please report it with the steps you took.

## Notes
- Saves, settings and DLC from earlier releases carry over: copy your `userdata` folder into the
  new folder.
- Same requirements as before: WWE '13 Xbox 360 game files with title update 2.0.1.0, a 64-bit CPU
  with AVX2, and a graphics card with up-to-date Vulkan drivers.

# WWE '13 Recomp v1.2

## New
- **"Stretch to fill wide screens" setting.** On a monitor wider than the game's picture, you can now
  stretch the picture to the full width. The default stays the original letterboxed look with black
  bars at the sides. Found on the launcher's **Settings** page (a community contribution).
- **"Sync frames to the monitor" setting.** On by default (the same as before). If fullscreen stutters
  on a high refresh rate or FreeSync / G-SYNC monitor, turn it off on the launcher's **Settings** page.
  This affects Windows only; Linux keeps the setting saved but does not use it (a community contribution).

## Fixed
- **Saves now work when your controller isn't "controller 1" in Windows.** If another pad, an arcade
  stick or a virtual controller (Steam Input, DS4Windows and similar) was connected first, the game
  treated you as not signed in and never created a save. Now the first controller connected to the game
  is always the signed-in player (a community contribution).
- **The game starts from a folder with a non-English name (GitHub #10).** A game folder such as
  `...\Новая папка (3)\...` is now handled correctly, so **Play** no longer fails with a missing
  game files message. This also covers non-English names for update/DLC packages and disc images.
- **A non-English recomp folder no longer breaks the log or your settings.** The game now writes its
  log and reads `wwe13.toml` correctly when the folder it sits in has a non-English name.
- **The launcher no longer closes without doing anything when Windows can't open a graphics window
  (GitHub #8).** It now writes `logs\launcher.log` from the first moment, tries Direct3D 11, then
  Direct3D 12, then OpenGL, then software drawing, and if none works it shows a clear message with the
  location of the log instead of closing silently.
- **The Play page says when the PC can't run the game (GitHub #8).** If no graphics card with Vulkan
  support is found, it says the PC can't run it instead of starting a game that would fail a moment
  later.
- **No more purple or black boxes at 480p (GitHub #11).** An old test setting left in Windows could
  make matches show magenta bands and black rectangles at the 480p setting. The game no longer reacts
  to that setting at all.
- **The game no longer crashes at start-up on some two-graphics-card laptops (GitHub #13).** If the
  discrete card is still waking up when the game starts, the game now waits and checks for about three
  seconds instead of giving up and crashing.
- **A clear message when no graphics card can be used (GitHub #13).** Instead of crashing, the game
  now says it couldn't find a graphics card it can use, suggests updating the graphics driver, and on
  two-card laptops points to Windows Settings > System > Display > Graphics to set the game to
  "High performance". It then exits cleanly.

## Notes
- Saves, settings and DLC from v1.0 / v1.0.1 / v1.1 carry over: copy your `userdata` folder into the
  new folder.
- Same requirements as before: WWE '13 Xbox 360 game files with title update 2.0.1.0, a 64-bit CPU
  with AVX2, and a graphics card with up-to-date Vulkan drivers.
