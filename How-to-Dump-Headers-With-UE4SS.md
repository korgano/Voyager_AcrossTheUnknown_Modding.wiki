UE4SS is a tool used to dump UHTHeaders for Unreal Engine games. These can be used to generate game SDKs, as well as providing information for mod tool developers.

For information on generally using the tool, [read this tutorial](https://github.com/Dmgvol/UE_Modding/blob/main/ExpertModding/GeneratingUHT.md).

## How to Dump Voyager Headers

1. Download the latest experimental release, as it is the most up to date and likely to be compatible with UE 5.6.
2. Paste the zip files in the `<DRIVE>:\SteamLibrary\steamapps\common\Star Trek Voyager - Across the Unknown\STVoyager\Binaries\Win64` folder.
3. Unzip the file. You should see `dwmapi.dll` and a `ue4ss` folder.
4. Go into the `ue4ss` folder and create a `UE4SS_Signatures` folder.
5. Create a text file called `StaticConstructObject`.
6. Paste the following code in the file:
```
function Register()
    return "4C 8B DC 55 53 41 56 49 8D AB 28 FE FF FF 48 81 EC C0 02 00 00 48 8B"
end

function OnMatchFound(MatchAddress)
    return MatchAddress
end
```
7. Right click `StaticConstructObject`, select `Rename`, then change the file extension from `.txt` to `.lua`.
8. Start the game.
9. Press the `Dumper` button to see the dumper options.
10. Select `Generate UHT Compatible Headers`.