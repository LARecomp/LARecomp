# LARecomp

> [!CAUTION]
> LARecomp's code is not free to take. It is licensed under GPL-3.0-only with additional terms: if you use any of it in your own recomp, your whole project must be released under the same licence with its source published, and LARecomp must be credited. Copying it into private or uncredited projects is a licence violation. See License below.

A static recompilation of **Midnight Club: Los Angeles (Complete Edition)** for Windows and Linux (x86-64) and the Mac (Apple silicon), built on the ReXGlue SDK.

The launcher turns your own Xbox 360 copy into a game that runs directly on your computer. LARecomp's renderer uses Direct3D 12 or Vulkan on Windows, Vulkan on Linux and Metal on Mac through Plume.

You supply the game data. Nothing from the disc is included here. How to dump your own disc.

---

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [LARecomp-Launcher-x64.7z](../../releases) | Run installer → launch LARecomp |
| **Linux x64** | [LARecomp-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [LARecomp-Launcher-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

- The launcher is unsigned. Only continue past a warning if you trust the download.
- Windows: If SmartScreen warns you, choose **More info** then **Run anyway** if offered. Smart App Control has no one-time exception.
- Linux and Steam Deck: Steam Deck hardware is unverified.
- Mac (macOS 26 or later): If macOS cannot verify the developer, go to **System Settings > Privacy & Security > Open Anyway** and confirm.

1. Select **Start**. Use **Choose the disc image** for your Xbox 360 Complete Edition `.iso` (USA and Europe), or **Choose a folder** for the extracted files. Pick the folder containing `default.xex`.
2. Select **Next**, choose an install folder and check the space shown. Allow about 6 GB, plus room for the game files. Select **Next**.
3. Choose **Stable**, then **Next** and **Install**. Stay connected while the launcher downloads what it needs and builds the game on your computer. On Mac, install Apple's Command Line Tools if prompted.
4. Select **Play**. The game finishes any graphics preparation left over from setup. In the game, choose **+ NEW PROFILE**, enter a name and select **PLAY**. If the game finds a Xenia or RPCS3 save, you can import it or start fresh.

See Getting Started for the full steps and Troubleshooting if setup stops.

---

## What you get

**One window for online play and mods.** Press **F6** to open **LARECOMP ONLINE**. On a Mac, hold **Fn** or **Globe** with **F6** if needed. With a controller, choose **SERVER BROWSER** or **FRIENDS** under **SYSTEM LINK** or **XBOX LIVE**. Use the shoulder buttons to switch between **Servers**, **Friends**, **My profile** and **Mods**. Add a friend with their code or from **Recent**. Rooms hold up to 31 players, or 16 on servers that accept online version 1. A race takes up to 16.

**Your car and camera.** In the paint shop, open **CARBON FIBER** to choose a finish for each group of parts. The choices stay with that car. Motorcycles have one choice for the tail, tank and cowl together. Under **SETTINGS > GAMEPLAY > CAMERA**, adjust the chase camera or move your seat in the cockpit. Each view has its own **FOV** setting.

The game boots to the menu, free roam and races work, and saves load. On top of that:

**Its own renderer.** It adds HDR, ambient occlusion, upscalers (FSR, DLSS), frame generation, ray traced effects and texture mods; what is offered depends on the graphics card. The old Xenia GPU emulation is kept as a hidden compatibility renderer for PCs where the native one will not start.

**Runs properly above 30 FPS.** The original code locks the simulation to a fixed 30 Hz timestep, and the well-known Xenia unlock makes the game run at double speed. LARecomp feeds the simulation the real measured frame time instead, so physics, camera and traffic behave the same at 30, 60, 120 and 144 FPS.

**Smooth frame pacing.** Frame times used to land on a 15.625 ms grid, which is Windows' default timer resolution rather than anything about the display. Raising timer resolution and taking presentation off vsync removed it and gained about 30% throughput.

**Camera and suspension that do not break at high frame rates.** Chase camera lag, chassis roll and the ground depth filter step with continuous-time exponential decay calibrated against the 30 FPS console curve, so they behave identically at any frame rate.

**Ultrawide and tall windows.** A 21:9 or 32:9 window gets a wider view instead of black bars (the vertical field of view stays the game's), and a taller one (16:10 such as 1920x1200 or the Steam Deck's 1280x800, 4:3, 5:4, even a portrait window) shows more above and below instead (the width of the view stays the game's), with the HUD at 16:9 in the middle either way. HUD WIDTH (pause menu, INTERFACE > UI; `hud_width`, applies at once) moves the HUD's corner pieces (minimap, speedometer, race position, lap and time, the phone) out toward the screen edges (the sides of a wide picture, the top and bottom of a tall one): CENTERED (the default) keeps them in the middle, WIDER moves them halfway, FULL puts each as far from its edge as on a 16:9 screen. The file takes any number from 0 to 100 (50 and 100 are WIDER and FULL). ASPECT RATIO (pause menu, DISPLAY; `aspect_ratio`, applies at once) is AUTO by default, the window's own shape; 16:9, 16:10, 21:9 and 32:9 keep that shape whatever the window is and leave pure black bars where the window is not that shape (21:9 on a 16:9 monitor has bars above and below, 16:9 on an ultrawide one at the sides). The Xenia renderer keeps 16:9 with bars in a window taller than that.

**A settings menu inside the game.** Press Start or Escape and open the SETTINGS tab: RECOMP SETTINGS, GRAPHICS, GAMEPLAY, CONTROLLER, INTERFACE and EXTRAS. Changes apply immediately and save when you leave the submenu.

**Quality of life.** An ISO install wizard if game files are missing, save import from Xenia and RPCS3, custom MP3 radio, Discord Rich Presence, a mod loader, a speedometer that switches between mph and km/h, and a language picker for the five translations on the disc: English, Spanish, French, German and Italian (Portuguese too, once a mod supplies its text).

---

## License

LARecomp is free software under GPL-3.0-only with additional terms. See NOTICE for attribution and third-party license information.
