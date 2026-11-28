# Installing TWiLight Menu++

1. Download the latest [`TWiLightMenu-DSi.7z`](https://github.com/DS-Homebrew/TWiLightMenu/releases/latest/download/TWiLightMenu-DSi.7z)
    - If it does not download, see the [release page](https://github.com/DS-Homebrew/TWiLightMenu/releases/latest) and scroll down to `Assets` to download the file
1. Extract `TWiLightMenu-DSi.7z`
    - If you're using Windows, right-click on `TWiLightMenu-DSi.7z`, click `Show more options` (if using Win11), hover over `7-zip`, then click `Open archive`
1. If Unlaunch is not installed, delete `boot.nds` from the root of your SD card
1. From `TWiLightMenu-DSi`, copy the following files/folders to your SD card root:
    - `_nds`
    - `BOOT.NDS`
    - `roms`
    - If hiyaCFW is installed, copy the `title` folder to your SD card root as well

::: warning

If you get an error thats says **"The filename you've specified is either invalid or too long. Specify a different filename"**, this means you are using the built in Windows Extractor and you must use a compatible extractor such as [7-zip](https://7-zip.org/) as specified in the [getting started](get-started.html) section.

:::

::: tip

If you want to play games from before the DS(i) & GBA and/or use other additional features (known as add-ons), see [Installing Add-ons](https://wiki.ds-homebrew.com/twilightmenu/installing-addons?tab=manual).

:::

### After installation

Run the [exploit that you used](launching-the-exploit.html) to start dumpTool, and TWiLight Menu++ will then start. It will ask you to select your language and region. These do not need to match your console's language or region so set them to whichever you prefer.

::: tip

Continue to [Installing Unlaunch](installing-unlaunch.html) (Optional)

:::
