# Liminalcore - VR profile for UEVR (version 1)

Made by Lowtide. Built and tested with UEVR Nightly 01143.

This profile makes Liminalcore playable in VR: stereo 3D, full head tracking, walking in the direction you look, and controls on a gamepad, the Meta Quest controllers, or keyboard and mouse. It also makes the game's menus work with a controller, makes reflections match in both eyes, and smooths out stairs.


## What you need

- Liminalcore on Steam.
- UEVR Nightly 01143: https://github.com/praydog/UEVR-nightly/releases/tag/nightly-01143-4ee5c6b6162dee2291fc75f9dfc57667f6d45a2d
  Newer nightlies may work too, but this profile was made and tested on 01143. UEVR needs .NET 6.0 (it tells you on first start if it's missing). UEVR's own guide: https://docs.uevr.io/
- A PC VR headset. Tested: Meta Quest 3 over a Quest Link cable at 72 Hz, with OpenXR. Other headsets and their controllers have not been tested.
- Optional: a gamepad. Tested with a PS5 controller.


## Install

With the UEVR Easy Injector: click Liminalcore, Search Profile Online, then you'll see my profile by Lowtide. Press Install, then go to step 4.

Or by hand, with the folder from this zip:

1. Open File Explorer, type %APPDATA% in the address bar and press Enter. Open the UnrealVRMod folder there (create it if it doesn't exist).
2. Copy the Liminalcore-Win64-Shipping folder from this zip into the UnrealVRMod folder. If a Liminalcore-Win64-Shipping folder is already there, rename or delete it first.
3. Check that this file exists: %APPDATA%\UnrealVRMod\Liminalcore-Win64-Shipping\config.txt
   It must not end up one folder deeper (Liminalcore-Win64-Shipping\Liminalcore-Win64-Shipping\config.txt).
4. Connect your headset (Quest: start Quest Link), then start the game.
5. Inject with the UEVR Easy Injector, using praydog's UEVR and OpenXR.

To remove the profile, delete the Liminalcore-Win64-Shipping folder from %APPDATA%\UnrealVRMod.


## Game settings

- Tested with the game's graphics at their highest settings and NVIDIA DLSS on, on an RTX 4090. Other upscalers and other graphics cards have not been tested.
- Quest: turn ASW off. In the Oculus Debug Tool, set Asynchronous Spacewarp to Disabled. With ASW on, the picture can warp and the frame rate can drop to half the headset's refresh rate (36 fps at 72 Hz). The setting resets whenever the Meta Quest Link app restarts, so check it before you play.


## Controls

UEVR passes the Quest controllers to the game as a gamepad, so every controller shares one layout: Quest A = Cross, B = Square, X = Circle, Y = Triangle, grips = L1/R1, triggers = L2/R2, stick clicks = L3/R3, left menu button = Options. The lists below spell it out for each controller.


### PS5 controller (Xbox names in brackets)

Playing:

- Left stick: walk (you walk in the direction you look)
- Right stick: turn
- L3 (click the left stick): sprint on/off
- Cross [A]: interact
- Options [Menu/Start]: pause menu

Menus (main menu, pause menu, settings, chapters and credits):

- Left stick or D-pad: move the highlight
- Left/right on a slider, checkbox or option list: change it
- Cross [A]: select
- Circle [B]: back (Resume in the pause menu)

UEVR menu: press both sticks in (L3 + R3).

Playing with a gamepad:

- Windows has to see a PS5 controller as an Xbox controller. Steam Input or DS4Windows does this. An Xbox controller has the same buttons and should work as it is, but only a PS5 controller has been tested.
- Put the Quest controllers down where nothing presses their buttons or triggers. UEVR ignores the gamepad while a Quest controller is in use and for 5 seconds after you last used a Quest button, stick, grip or trigger. A Quest trigger squeezed by whatever the controller lies on makes the gamepad seem dead.


### Meta Quest controllers

Playing:

- Left stick: walk (you walk in the direction you look)
- Right stick: turn
- Left stick click: sprint on/off
- A: interact
- Menu button on the left controller (three lines), short press: pause menu

Menus:

- Left stick: move the highlight
- Left/right on a slider, checkbox or option list: change it
- A: select
- X: back (Resume in the pause menu)

UEVR menu: click both sticks in at the same time.


### Keyboard and mouse

The game's own keys and mouse work as usual. The profile adds no keys of its own. Insert opens the UEVR menu (UEVR's own key).


## What the profile does

- You walk in the direction you look, and the right stick turns you smoothly.
- The camera's turn lag is off, so stick turns are smooth and immediate.
- On stairs, the camera's height is smoothed, so the steps don't jolt your view.
- Reflections on water and shiny floors look the same in both eyes and no longer pop in and out as you look around. They come from Lumen's 3D copy of the level instead of from what is on screen. Lamps and glowing decorations are kept in that copy, so their reflections stay visible from far away.
- The game's menus work with a controller, with a highlight in the game's own colour.
- The game renders at 70 percent resolution before DLSS upscales it (the game's own setting uses 66.7 percent). The number was chosen from measured frame times to keep 72 fps on the test PC.
- Virtual shadow maps are off (r.Shadow.Virtual.Enable 0), and r.OneFrameThreadLag is 0.
- The UEVR menu stays closed when you inject.


## Good to know

- Performance: tested on an RTX 4090 with an i9-14900K, a Quest 3 at 72 Hz, the game's graphics at their highest settings and DLSS on. If your PC struggles, open scripts\lc_resolution.lua (in the profile folder) in Notepad, change the 70.0 in the line "local VALUE = 70.0" to a lower number (for example 60.0), save, and restart the game. Or delete lc_resolution.lua to let the game's own upscaling setting decide the resolution again. While lc_resolution.lua is there, the game's upscaling quality setting does not change the resolution.
- Set UEVR's Resolution Scale before you play. Changing it while playing can break the picture in the right eye until you restart the game. If the right eye ever looks wrong after you change a graphics setting, restart the game.
- To recenter your view on a Quest, hold the Meta button on the right controller.
- Don't hold the right trigger (R2 on a PS5 controller) while the UEVR menu is open. It turns the sticks and buttons into camera-offset shortcuts, and UEVR saves the change.
- Opening or closing the UEVR menu with both stick clicks can also switch sprint on or off, because L3 is the sprint button. Click L3 again, or open the UEVR menu with Insert.
- If something doesn't work, include the log.txt from %APPDATA%\UnrealVRMod\Liminalcore-Win64-Shipping with your report. Copy it before you start the game again, because it is replaced every time.


## Credits

- Profile: Lowtide
- UEVR: praydog and the UEVR contributors - https://github.com/praydog/UEVR
- Liminalcore: made by Shadow Owl Studios and Ashen Studios. Please support them on Steam.
