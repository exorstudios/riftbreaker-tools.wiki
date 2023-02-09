# Material requirements
<details>
The Riftbreaker engine requires material files for any kind of texture used in the game, even for a GUI text to appear.

Any currently used material files can be found in " materials\scripts\* ".

You have to create a similar file for any new used textures, but not every texture requires its own file, multiple can be written into a single file.

For information on the textures themselves, check [DDS files](https://github.com/exorstudios/riftbreaker-tools/wiki/Modding%3A-GUI---Texture-files/_edit#dds-files).
</details>

# DDS files
<details>
IMPORTANT

CHECK [Material requirements](https://github.com/exorstudios/riftbreaker-tools/wiki/Modding:-GUI---Texture-files#material-requirements) BEFORE ATTEMPTING CUSTOM GRAPHICS
Information

A DDS file is an image saved in a so called "DirectDraw Surface (DDS)" container format.

Riftbreaker uses it, as it's supported by GPU hardware and is stored in a compressed state inside video memory.
Requirement

Encoding must be

    RGBA 8
        R8G8B8A8 is the same as RGBA 8.
    ABGR 8.

Any other encoding type will cause the game to crash on startup.

Compression may be any of the following:

    uncompressed / none
    BC2 / DTX3
    BC3 / DTX5

Do not use "BC1 / DTX1" as it causes extremely noticeable artifacts. Note that DDS files use [lossy compression](https://en.wikipedia.org/wiki/Lossy_compression), so make sure not to compress anything you might need to edit later.
Creation / Editing recommendation

If you plan to create/modify such files, try testing out either [GIMP](https://www.gimp.org/) or [paint.net](https://www.getpaint.net/) as they is able to save a DDS file in many different DDS compressions.

Paint.net also offers things like saturation tool and temperature tool which helps creating / modifying files.
</details>