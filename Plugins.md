# Getting Started

## What is a "Plugin"

A Plugin is an element or item that will be placed on the dashboard (The main menu).  
Examples of Plugins are:
- A "Sub Menu" like the "File Explorer" Plugin, the several "Settings" plugins, or the game folder Plugins.
- An executable app, like the "Open PS2 Loader" Plugin, or the "Retroarch" Plugin.
- A Special Code Script plugin, like the "Return to Browser" plugin.

## How Plugins work  

Plugins can be made by using either "JSON" or "XML" markup languages and several examples of both formats exist already inside the "PLG" folder of OSDXMB to be used as templates.  
All files that have an extension ".json" or ".xml" inside the "PLG" folder will be scanned at boot, then processed and finally added to the main dashboard only if they follow the correct structure.

A Valid Plugin _needs_ to have the following properties:
- "**Name**", must be either a simple string or an string array.
- "**Icon**, can be a simple string or a number.
- "**Category**", must be a number.
- "**Type**", must be a simple string with one of the following values:
    - "ELF"
    - "SUBMENU"
    - "DIALOG"
    - "CODE"

### JSON format

JSON Plugins are limited on what they can do, but are simple enough to make and understand for most people.  
A Simple JSON plugin looks like this:

```
{
  "Name": "My App",
  "Description": "",
  "Icon": "TOOL",
  "Category": 5,
  "Type": "ELF",
  "Value": {
    "Path": [
      "{cwd}/APPS/MyApp/App.ELF",
      "mc?:/APPS/App.ELF",
      "mass?:/APPS/App.ELF"
    ],
    "Args": []
  },
  "CustomIcon": "{cwd}/APPS/MyApp/icon.png"
}
```

Let's analyze it to understand what's going on:

- The JSON format states that this should be an Object with some properties, encapsulated between the braces "{}".
- The First Property here is the "Name" Property, which will be used to show the "Title" of the element/item on the dashboard. This property can either be a single string like in the example provided, or a string _array_, which can be used to localize your Plugin to the 7 languages that the App support, like this:

```
{
  "Name": [
       "MyApp in English",
       "MyApp in French",
       "MyApp in Spanish",
       "MyApp in German",
       "MyApp in Italian",
       "MyApp in Dutch",
       "MyApp in Portuguese"
   ],
   "Other Properties": ...
}
```

> [!IMPORTANT]
> If you plan to use multiple languages, make sure there are exactly 7 strings
  (even if they are repeated), otherwise use the single string type.

- The "Description" Property is the same as the Name property, and will be used to show a text under the "Title" of the App on the main menu.
- Then we have the "Icon" property, which in this case is of a string type and it will show the "TOOL" Icon on the main menu. The Icon property uses only icons that are part of the current "Theme Icon Collection", these are Icons that are always loaded and can be used anywhere by using either his name or ID. The Icon's names and number IDs are all available inside "XMB/dash/dash_icons.json".
- Next is the "Category" Property. This is where the App will be located on the main menu, these are all the possible categories:
    - 0: User 
    - 1: Settings
    - 2: Photo
    - 3: Music
    - 4: Video
    - 5: Game
    - 6: Network
- This Plugin is of type "ELF". This Type tells OSDXMB that it has an additional "Value" property with the following parameters:
    - "Path": This is where the external ELF file is located, it can either be a single path as a simple string, or a string array with multiple paths to search for the first available element found. You can include as many paths as you want as an array, and they can use the "?" character on the root to scan all possible devices available. In this case, "mc?" and "mass?" will scan two memory cards and all available mass devices plugged into the console. You can also use the special word "{cwd}" to indicate the relative "OSDXMB" directory.
    - "Args": You can make your app run with arguments by default, which have to be on a string array. If your app doesn't need arguments, leave the array empty, but make sure to include the property.
- Finally, there's an extra special property called "CustomIcon", that can be used to load and display a custom Icon for your Plugin, in this case, this image is stored in the "APPS/MyApp/" directory relative to the OSDXMB folder. If the image is not found, it will use the "Icon" property instead.


***

### JSON Sub-Menus

This is an example of a JSON plugin that creates a Sub Menu with launchable ELFs.  

For now, we will focus on this example on a simple Sub Menu with launchable ELFs to use as a template.  
Place the following content of the file on a JSON file inside the "PLG" folder to enable it.  
The name of the plugins can be anything you want, as long as it ends in ".json" or ".xml.  
The plugins will be loaded in alphabetical order, that's why in the plugins included with OSDXMB they are prefixed with the category and then a number to define where they are placed in the list.  

This example creates a Folder Item in the Game Category called "Open PS2 Loader Collection" and shows 3 launchable ELFs inside it.  

```
{
  "Name": [
    "Open PS2 Loader Collection",
    "Open PS2 Loader Collection",
    "Colección Open PS2 Loader",
    "Open PS2 Loader Collection",
    "Open PS2 Loader Collection",
    "Open PS2 Loader Collection",
    "Open PS2 Loader Collection"
  ],
  "Description": "",
  "Icon": "FOLDER",
  "Category": 5,
  "Type": "SUBMENU",
  "Value": {
    "Default": 0,
    "Items": [
      {
        "Name": "Open PS2 Loader v1.2.0",
        "Description": "",
        "Type": "ELF",
        "Icon": "TOOL",
        "CustomIcon": "{cwd}/APPS/OPL/ico.png",
        "Value": {
          "Path": [
            "{cwd}/APPS/OPL/OPNPS2LD.ELF",
            "mc?:/APPS/OPNPS2LD.ELF",
            "mass?:/APPS/OPNPS2LD.ELF",
            "hdd:__common/APPS/OPNPS2LD.ELF"
          ],
          "Args": []
        }
      },
      {
        "Name": "Open PS2 Loader MMCE",
        "Description": "",
        "Type": "ELF",
        "Icon": "TOOL",
        "CustomIcon": "{cwd}/APPS/OPL/ico.png",
        "Value": {
          "Path": [
            "{cwd}/APPS/OPL/OPNPS2LD.ELF"
          ],
          "Args": []
        }
      },
      {
        "Name": "Open PS2 Loader HDD",
        "Description": "",
        "Type": "ELF",
        "Icon": "TOOL",
        "CustomIcon": "{cwd}/APPS/OPL/ico.png",
        "Value": {
          "Path": [
            "{cwd}/APPS/OPL/OPNPS2LD.ELF"
          ],
          "Args": []
        }
      }
    ]
  }
}
```

- This plugin uses the "SUBMENU" Type, that tells OSDXMB that the plugin has an Object "Value" with the following Properties:
    - "Default": A number, the first ID that OSDXMB will try to highlight when opening the menu, and the property that will be updated when exiting the menu to remember the last highlighted item inside this sub menu.
    - "Items": An Object Array that has the Elements/Items of this Sub-Menu.
- Now, inside the "Items" Object, you can place as many elements of the "Plugin" type as you'd like. They can be either Apps, or more Sub Menus! In this case, 3 different versions of OpenPS2Loader were placed that can be executed (Paths are only for demonstration, and have not been set, give each item its own path/s).