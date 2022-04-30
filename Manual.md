## General
The basic workflow of Game Editor consists of three steps:
1. Extract a game file ([Extract Game](#extract-game))
2. Edit or Randomize the game ([Edit Game](#edit-game))
3. Rebuild the game file ([Rebuild Game](#rebuild-game)) or Export a LayeredFS patch ([Export LayeredFS](#export-layeredfs))


## Menubar
![Menubar](https://user-images.githubusercontent.com/44297391/166115897-fb3c0e23-d28c-410a-a296-08dc20a2f6d3.png)

#### Language
  * `Deutsch`: Change the language of the program to German.
  * `English`: Change the language of the program to English.

#### Help
  * `About Game Editor...`: Shows an about dialog containing the link to this repository.
  * `Check for Updates...`: Checks this repository for new releases of the software.

## CIA/3DS Tools
![CIA/3DS Tools](https://user-images.githubusercontent.com/44297391/166115898-3702e328-479f-4301-80a4-7a8211a55947.png)

#### Extract Game
This option is used to extract a CIA or 3DS file. The created folder can then be edited and rebuilt.

You need to select the following things:
  1. The CIA or 3DS file to extract.
  2. The target folder where the game should be extracted to.

#### Rebuild Game
This option is used to rebuild a CIA or 3DS file from an existing game folder.

You need to select the following things:
  1. The game folder to rebuild.
  2. The target CIA or 3DS file.
  3. After rebuilding, you will be asked if you want to delete the game folder (to save space). If you choose to do so, you will be asked whether you want to save the changes made before or not.

#### Export LayeredFS
This option is used to create a LayeredFS patch for 3DS or Citra.

You need to select the following things:
  1. Choose whether you want to create the LayeredFS patch for 3DS or Citra.
  2. The game folder from which the LayeredFS patch should be created.
  3. The target ZIP file.

You can apply the patch as follows:
  * for 3DS: extract the ZIP file to your SD card at `/luma/titles/<title-id>/`
  * for Citra: extract the ZIP file to Citra's mods folder at `/%AppData%/Citra/load/mods/<title-id>/`


## Editor Tools
![Editor Tools](https://user-images.githubusercontent.com/44297391/166115900-3474a9a7-b758-44c7-a9b4-70357c64d946.png)

#### Edit Game
This option is used to edit or randomize a game by loading the corresponding plugin.

You need to select the following things:
  1. The game folder to edit/randomize.

#### Import Settings
This option is used to import a settings file into a suitable game folder to load a specific configuration. Note that you still need to edit the game to apply the changes.

You need to select the following things:
  1. The settings file to import.
  2. The game folder to import the settings to.

#### Export Settings
This option is used to export a settings file from the configuration in a game folder.

You need to select the following things:
  1. The game folder whose configuration you want to export.
  2. The target settings file to save the configuration to.
