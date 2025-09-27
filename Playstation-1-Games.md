## Setup

OSD-XMB can list and launch PlayStation 1 games through [POPStarter](https://www.psx-place.com/threads/popstarter.19139/).  
Games will be automatically listed on the "Game" category under a folder named "Playstation".  
The setup for POPStarter games and all related info can be browsed [here](https://web.archive.org/web/20250419152805/https://bitbucket.org/ShaolinAssassin/popstarter-documentation-stuff/wiki/Home).

### USB Games

- Create a directory named "POPS" at the root of your USB Drive (mass?:/POPS/).
- Place the following files inside that directory:
    - `POPS.ELF`
    - `POPSTARTER.ELF`
    - `POPS_IOX.PAK`
    - `IGR_BG.TM2` (Optional) 
    - `IGR_NO.TM2` (Optional)
    - `IGR_YES.TM2` (Optional) 
- Place your Games on VCD format, file name will be the displayed name on OSD-XMB.
- Game ELFs are created automatically when launched.

### Internal HDD Games

- Format your HDD as "APA".
- Create a directory named "POPS" inside the "__common" partition.
- Place the following files inside that directory:
    - `POPS.ELF`
    - `POPSTARTER.ELF`
    - `IOPRP252.IMG`
    - `IGR_BG.TM2` (Optional) 
    - `IGR_NO.TM2` (Optional)
    - `IGR_YES.TM2` (Optional) 
- Create a partition named "__.POPS"
- Place your Games on VCD format, file name will be the displayed name on OSD-XMB.
- Game ELFs are created automatically when launched.

## Game Settings

### Global Settings

OSD-XMB lets the user change some settings (cheats) for _all_ games:
- "Upscaler": Forces `480p` Cheat.
- "Smoothing": Forces `SMOOTH` Cheat.
- "In-Game Reset Mode": Choose between different IGR button combos:
    - Default: POPStarter default IGR Combo.
    - Mode 1: L1 + L2 + R1 + R2 + X + Dpad Down
    - Mode 2: SELECT + START
    - Mode 3: L1 + L2 + R1 + R2 + SELECT + START
    - Modes 1 through 3 without menu (forced shutdown).
    - No IGR: Disables the IGR combo.
- "HD TV Fix": Forces `HDTVFIX` Cheat.
- "Widescreen Mode": Choose between several widescreen options:
    - "No": Default 4:3 display mode.
    - "16:9": Forces `WIDESCREEN` Cheat.
    - "Ultra": Forces `ULTRA_WIDESCREEN` Cheat.
    - "x3": Forces "EYEFINITY" Cheat.
- "Scanlines": Forces `SCANLINES` Cheat.

To change these settings, go to "Game Settings" under the "Settings" category on the Main Menu.

### Per-Game Settings

There are some additional settings to enable compatibility modes for games with issues or for personal preferences.
To change these settings, highlight your desired game, press "Triangle" to open the Options menu for that game and choose "Settings" to open the Dialog Screen. Here you can change these options:

* Compatibility Mode.
* Code Cache Addon.
* Sub CD Status.
* PAL Patcher.
* Sound Mode.
* DPAD to Left Stick.
* Virtual Memory Cards.

Remember to save these settings by using the "Accept" button on the Dialog Screen.

## Game Images

OSD-XMB supports the use of custom Icons, Backgrounds and/or Name Boxes for your games, just like official PS3 and PSP games do.
We refer to these game resources as "Game Art", and can be obtained or manually created in several ways.

### OSD-XMB official Art files

OSD-XMB has an Art Database from where it can download images for your games. In order to do this, you must:
* Have your PS2 connected to the internet.
* Enable Internet Connection on OSD-XMB by the use of the "Network Settings" option under the "Settings" category.
* Go to the "Game Resources Updater" option under the "Network" category to manually search and download game images available for your games, or browse your game list and patiently let OSD-XMB download game images (indicated by the loading icon at the upper right corner).

You can also go to the [Game Art Database](https://github.com/HiroTex/OSD-XMB-ARTDB) directly and download your game's Art manually and copy them into the "ART" folder on your OSD-XMB assets directory.

### Custom Art files

You can place your own custom Art files for your games.  
Following Sony's official image naming schemes, OSD-XMB let you customize these 3 files:
* `ICON0.PNG` (Main Icon).
* `PIC1.PNG` (Background image).
* `PIC2.PNG` (Additional Name Box image).

Image resolutions are not mandatory, but it is recommended to use the following resolutions:
* `ICON0`: 128x128
* `PIC1`: 640x448
* `PIC2`: 310x250

You can place any of these three files inside the Game's `Game-ID` folder (you must know your Game's `Game-ID` and create a folder inside the ART directory on the OSD-XMB assets directory), OSD-XMB comes with many examples of this for some games.