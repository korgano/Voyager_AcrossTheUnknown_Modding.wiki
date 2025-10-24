[uAssetGUI](https://github.com/atenfyr/UAssetGUI) is a tool that allows for editing specific types of Unreal assets or converting those assets to/from JSON format for editing with VS Code. 

Use [retoc](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/wiki/Modding-Tools) to extract pairs of `.uasset` and `.uexp` files. After editing, you will need to use retoc to repack the edited files into a set of `.pak/utoc/.ucas` files.

## Setting up uAssetGUI

To set up uAssetGUI, we will be following the steps from the [Getting Started With UAssetGUI](https://unofficial-modding-guide.com/posts/uassetmodding/) tutorial on Unofficial Modding Guide. These steps have been modified to reflect Star Trek: Voyager - Across the Unknown.

```
Download Mappings file: Mapping File

Open UAssetGUI and set the Engine version to 5.6 at the top right drop-down.

Go to Utils > Import mappings… and select and open the mapping file downloaded from [Mappings](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/tree/main/Mappings).

Finally, next to the drop-down where you set the engine version - select the mapping file you just opened from the drop-down.
```

Once this is done, you can open all Voyager - Across the Unknown Retoc extracted uAsset/uEXP pairs without issues.

## Modding With uAssetGUI and VS Code

1. Open the asset file you want to edit. In this case, we are opening one of the assets for the Emanations questline.

![General Information view of first Emanations asset.]()

2. For this tutorial, we will be repurposing the existing asset to create an new special questline. Change the name from `Emanations` to `QUEST_NAME`.

![General Information view of first Emanations asset, PackageName highlighted after editing.]()

3. Click `NameMap` on the left hand navigation menu and replace every instance of `Emanations` with `QUEST_NAME`.

![NameMap view of first Emanations asset, last item highlighted after editing.]()

4. Click `View`, then `Recalculate Nodes` or hit `Shift + F5` to recalculate values for certain items.

![NameMap view of first Emanations asset, Recalculate Nodes highlighted on main menu dropdown.]()

5. Once this is done, all exports on the navigation submenu should contain your `QUEST_NAME`.

![General Information view of first Emanations asset with updated QUEST_NAME applied to exports.]()

6. Under `Export 2`, select the first item under it. This contains the name of the quest. Edit it to `QUEST_NAME`.

![Editing the displayed name of the questline.]()

7. Under `Export 2`, select `Requirements`. This contains many of the settings that will control how and where the quest spawns. For example, `RequiredSystemIndex` controls what system in the sector the quest can spawn in. In this case, it is the third system, since indexes start at 0.

![Spawn requirements for the questline.]()

8. Next will be converting assets to JSON. This will make editing all the instances of Emanations much faster and easier. Open `DA_SpecialPoI_[QUEST_NAME]_Event#.usasset` in uAssetGUI.

![Opening an Event uAsset to edit.]()

9. Click `Save As` on the main menu, copy the file name, then save as JSON. Clicking on the original asset before changing `Save as type` to JSON will allow you to copy the name quickly and efficiently.

![Saving an Event uAsset as a JSON to edit.]()

10. 