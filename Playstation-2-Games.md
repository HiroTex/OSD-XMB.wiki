## Setup

OSD-XMB can list and launch PlayStation 2 games through [neutrino](https://github.com/rickgaiser/neutrino).
Games will be automatically listed on the "Game" category under a folder named "Playstation 2".
Most devices are supported and are compatible together, but there are some exceptions:

- MMCE and MX4SIO: These devices cannot be used together, only one must be enabled at a time.
- APA HDD and exFAT HDD: These formats are not compatible, only one must be enabled at a time.

### USB and MMCE Games

* Place your *ISO* format Games on a "DVD" Folder (or "CD" folder for CD based games) at the root of your device or inside a "PS2" folder (device:/PS2/DVD).
* MMCE and USB are always enabled by default.

### MX4SIO Games

* Place your *ISO* format Games on a "DVD" Folder (or "CD" folder for CD based games) at the root of your MX4SIO device, or inside a "PS2" folder (mass?:/PS2/DVD).
* Enable MX4SIO support inside the `athena.ini` file by switching the MMCE line (enabled by default) and the mx4sio line (disabled by default).
```  
mmceman = false
mx4sio_bd = true
```  

### HDL Games (APA HDDs)

* Install your HD Loader games on your APA formatted HDD.
* APA format is always enabled by default.

### exFAT HDD Games

* Format your HDD in "APA-Jail" format using the [PSSBN](https://github.com/CosmicScale/PSBBN-Definitive-English-Patch) guide.
* Place your *ISO* format Games on a "DVD" Folder (or "CD" folder for CD based games) at the root of your exFAT HDD, or inside a "PS2" folder (mass?:/PS2/DVD).
* Enable exFAT HDD support inside the `athena.ini` file by switching the PS2FS line (enabled by default) and the ATA line (disabled by default).
```  
ps2fs = false
ata_bd = true
```  

### UDPBD Games (Network)

* Follow [this guide](https://github.com/HiroTex/OSD-XMB/discussions/60#discussioncomment-14269195).

## Game Settings

### Global Settings

OSD-XMB lets the user change some settings for _all_ games:
- PS2 Logo: Set if the game should display the "Playstation 2" Logo at start. Disable this if your console doesn't have a mod-chip and cannot play games from other regions (forces argument `-logo`).
- Debug Colors: Set if it should display Debug Colors to indicate checks and potential issues at the start of the games (forces argument `-dbc`).
- GSM: Set if Progressive Mode should be set when launching games (forces argument `-gsm=fp`).

To change this settings, go to "Game Settings" under the "Settings" category on the Main Menu.

### Per-Game Settings

There are some additional settings to create Virtual Memory Cards for games and to enable compatibility modes for games with issues.
To change these settings, highlight your desired game, press "Triangle" to open the Options menu for that game and choose "Settings" to open the Dialog Screen. Here you can change these options:

* Virtual Memory Card 1: Create or Disable the use of a VMC for this game on Slot 1.
* Virtual Memory Card 2: Create or Disable the use of a VMC for this game on Slot 2.
* IOP: Fast reads
* IOP: Sync reads
* IOP: Emulate DVD-DL
* IOP: Fix game buffer overrun
* EE : Unhook syscalls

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

### Manually create Art files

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