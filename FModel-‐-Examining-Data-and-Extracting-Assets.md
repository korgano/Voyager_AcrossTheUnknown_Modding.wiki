[Fmodel](https://fmodel.app/) is a tool for data-mining Unreal Engine games. If properly configured, it can be used to extract raw assets (images, textures, models, audio) for modification and replacement via mod toolkits.

# Configuration
Setting up Fmodel for Voyager - Across the Unknown requires you to add the game to Fmodel:

[![Fmodel Tutorial](https://img.youtube.com/vi/5Y1E9y6OAK4/0.jpg)](https://www.youtube.com/watch?v=5Y1E9y6OAK4)

## Adding the Game Mappings
To inspect and/or extract files from the demo/game, Fmodel requires a mappings file to properly understand the data from the game. Download the mappings file [here](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/tree/main/Mappings).

1. Download the mappings file and place it in your Voyager modding folder.
2. Open Fmodel.
3. Click `Settings`.

![Fmodel interface loaded into Voyager - Across the Universe, Settings highlighted](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-001.png?raw=true)

4. In the `General`, click the checkbox next to `Local Mapping File`.
5. Click the `...` button to the right of `Mapping File Path`.

![Fmodel interface loaded General Settings](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-002.png?raw=true)

6. Click `OK` at the bottom.
7. Fmodel may restart after this.

Once this is done, you can open any files within the demo/game.

## Loading Settings
There are several loading settings for games in Fmodel. To have the easiest time exploring the game files, set `Loading Mode` to `All`.

`Multiple` can also work.

## Navigating the File Structure
**NOTE:** This tutorial is based on the demo. Some folders shown here may no longer exist in the final game.

To explore the files of Voyager - Across the Universe, we start by loading the demo/game into Fmodel with the mappings file loaded.

1. You should see a list of files that includes `STVoyager-Windows` in `.pak/.utoc` formats. Set `Loading Mode` to `Multiple` or `All`, then click `Load`.

![Fmodel interface loaded into Voyager - Across the Universe, STVoyager-Windows.utoc highlighted](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-003.png?raw=true)

2. Once loading is complete, you should see two folders on the left pane. Click on `STVoyager`.

![Fmodel interface loaded into Voyager - Across the Universe, game files loaded, STVoyager folder highlighted](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-004.png?raw=true)

3. The expanded `STVoyager` folder has two folders inside it: `Plugins` and `Content`. Click on `Content`.

![Fmodel interface loaded into Voyager - Across the Universe, STVoyager folder expanded, Content folder highlighted](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-005.png?raw=true)

4. The expanded `Content` folder contains five items - `Blueprints` (4 items), `CombatPrototype` (folder), `Splash` (folder with 1 item), `Startup` (folder with 1 item), and `STVoyager` (folder with most game files). Click on `StVoyager`.

![Fmodel interface loaded into Voyager - Across the Universe, Content folder expanded, STVoyager folder highlighted](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-006.png?raw=true)

5. The expanded `STVoyager` folder contains a number of subfolders, many with their own subfolders.

![Fmodel interface loaded into Voyager - Across the Universe, STVoyager folder expanded to show primary folders](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-007.png?raw=true)

6. Investigating the `Questlines` folder. On the left, we can see that `Questlines` has five subfolders: `AWM_Generic_Images` (with 1 generic planet image asset), `Global`, `Main`, `PoI` (Point of Interest), and `ReusableItems`. `PoI` has five subfolders of its own: `CombatPOI`, `GeneralPoI`, `NonResourcePOI`, `POI_Images`, and `SpecialPoI`.

![Fmodel interface loaded into Voyager - Across the Universe, Questlines and PoI folders expanded](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-008.png?raw=true)

7. We will select `SpecialPoI` for further investigation.

![Fmodel interface loaded into Voyager - Across the Universe, SpecialPoI folder highlighted](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-009.png?raw=true)

8. Loading the `SpecialPoI` folder reveals that there is a questline for the [season 1 episode Emanations](https://sfdebris.com/videos/startrek/v809.php). This questline has four files which we'll look at.

![Fmodel interface loaded into Voyager - Across the Universe, SpecialPoI folder expanded and displaying the Emanations quest files](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-010.png?raw=true)

9. Looking at the first file, we can see that there's a lot going on. It may be better for you to examine the file in a code editor like VS Code.

![Fmodel interface loaded into Voyager - Across the Universe, SpecialPoI folder expanded, first Emanations quest file highlighted and opened](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-011.png?raw=true)

10. Right click on the file, and a submenu will appear.

![Fmodel interface loaded into Voyager - Across the Universe, SpecialPoI folder expanded, first Emanations quest file highlighted and submenu visible](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-012.png?raw=true)

11. For most files, selecting `Save properties (.json)` is the correct choice. This will generate a JSON file that can be searched using tools like Agent Ransack for specific information.

![Fmodel interface loaded into Voyager - Across the Universe, SpecialPoI folder expanded, first Emanations quest file highlighted and Save properties (.json) selected](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/fmodel/Voy-Tut-Fmodel-013.png?raw=true)

Use `Save Texture` for image files, `Save Model` for meshes, and `Save Animation` for animations.

`Export rawdata (.uasset)` is, for all intents and purposes, useless, as most .uasset files cannot be reimported into Uneal Engine, nor modded with uAssetGUI.