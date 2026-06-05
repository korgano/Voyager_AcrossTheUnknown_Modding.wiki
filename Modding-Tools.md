# Full Game

Extracting assets from the full game requires the use of an AES key ([see the AES Keys page](AES-Keys.md)).

The full game requires Unreal Signature Bypass to run mods.

## File Extractor/Packer

`retoc` + `TUW GUI` is the primary tool used to unpack and pack data for use in mods.

After unpacking the ZIP file, click on `Tuw_retoc.exe`.

### Switch modes
To switch between modes, follow these steps:

1. Click `Menu`.
2. Select your specific mode (`IOStore retoc Unpack/Repack GUI`).

### Extracting Assets
To extract assets from the demo, follow these steps:

![Retoc configuration to extract assets from Voyager - Across the Unknown demo](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/retoc/Voy-Tut-Retoc-001.png?raw=true)

1. Under `Input Path`, click browse and navigate to the Steam library path: `[DRIVE LETTER]:\SteamLibrary\steamapps\common\Star Trek Voyager - Across the Unknown Demo\STVoyager\Content\Paks`.
2. Set `Output Path` to whatever folder you want to dump assets to.
3. (OPTIONAL) Set a filter to restrict the amount of files being extracted.
6. Grab [AES Key](AES-Keys.md) and place in `AES Key` field.
5. Set `Engine version override` to `UE5_6`.
6. Click `Run`.

The content will be extracted to `[TARGET FOLDER]\STVoyager\Content\STVoyager\[SUBFOLDER]`.

## Unreal Signature Bypass


***


### Creating and Packing Mods
To pack mods for the demo, follow these steps:

![Retoc configuration to pack mods for Voyager - Across the Unknown demo](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/retoc/Voy-Tut-Retoc-002.png?raw=true)

1. Create a folder called `[MODNAME]`.
2. Paste a copy of `STVoyager\Content\STVoyager\[SUBFOLDER CONTAINING ASSETS TO MOD]` inside of folder `[MODNAME]`.
3. Delete any unnecessary assets.
4. Set `Input directory` to `[MODNAME]`.
5. Set `Output .utoc file` to `[MODNAME]\Voy_[MODNAME]_P.utoc`.
6. Set `Engine version override` to `UE5_6`.
7. (OPTIONAL) Set `Batch file name` to `[MODNAME]` if you want to make a batch file that'll automate this task in the future.
8. Click `Run`.

***

# Demo (October 2025)
There are three tools that are known to work on the demo version of the game.

[Download the tools from the repo.](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/tree/main/ModdingTools)

## File Extractor/Packer

`retoc` + `TUW GUI` is the primary tool used to unpack and pack data for use in mods.

After unpacking the ZIP file, click on `Tuw_retoc.exe`.

### Extracting Assets
To extract assets from the demo, follow these steps:

![Retoc configuration to extract assets from Voyager - Across the Unknown demo](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/retoc/Voy-Tut-Retoc-001.png?raw=true)

1. Under `Input Path`, click browse and navigate to the Steam library path: `[DRIVE LETTER]:\SteamLibrary\steamapps\common\Star Trek Voyager - Across the Unknown Demo\STVoyager\Content\Paks`.
2. Set `Output Path` to whatever folder you want to dump assets to.
3. (OPTIONAL) Set a filter to restrict the amount of files being extracted.
4. Set `Engine version override` to `UE5_6`.
5. Click `Run`.

The content will be extracted to `[TARGET FOLDER]\STVoyager\Content\STVoyager\[SUBFOLDER]`.


***


### Creating and Packing Mods
To pack mods for the demo, follow these steps:

![Retoc configuration to pack mods for Voyager - Across the Unknown demo](https://github.com/korgano/Voyager_AcrossTheUnknown_Modding/blob/main/Media/Tutorials/retoc/Voy-Tut-Retoc-002.png?raw=true)

1. Create a folder called `[MODNAME]`.
2. Paste a copy of `STVoyager\Content\STVoyager\[SUBFOLDER CONTAINING ASSETS TO MOD]` inside of folder `[MODNAME]`.
3. Delete any unnecessary assets.
4. Set `Input directory` to `[MODNAME]`.
5. Set `Output .utoc file` to `[MODNAME]\Voy_[MODNAME]_P.utoc`.
6. Set `Engine version override` to `UE5_6`.
7. (OPTIONAL) Set `Batch file name` to `[MODNAME]` if you want to make a batch file that'll automate this task in the future.
8. Click `Run`.