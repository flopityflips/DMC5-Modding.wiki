This is a collection of resources used to mod the 2019 CAPCOM Game Devil May Cry 5. This game runs on their proprietary RE Engine and requires specific tools in order to edit and modify the files. Several other games including recent Resident Evil titles, Monster Hunter Rise & its expansions, and Street Fighter 6. You can find different sections on the sidebar with resources and tutorials for the various files that can currently be modified.

The main hub for support and questions is the Infernal Warks [forums](https://infernalwarks.boards.net/board/3/dmc5-modding-resources) and [Discord Server](https://discord.com/invite/nX5EzVU). If you have any issues, questions, or want to share your mods you can do so via these sites. Additional support and resources for DMC5 and other RE Engine games can be found at the [Modder's Haven Discord Server](https://discord.gg/9Vr2SJ3).

_**This page is currently a work in progress**_

***

# Tools:
## Extracting Files:
### __***[[RE Tool]](https://bit.ly/3Qd90Aa)***__
> Used with a PAK name list to extract the files of an RE Engine Game.

### ___**[[DMC5 PAK Name List File]](https://bit.ly/3Qe8ZMh)**___
> Use with RE Tool to extract `.pak` files.

### _[[Tyrant Asset Extractor]](https://bit.ly/3oOcSuV)_
> A tool to pick and choose which assets to extract from a `.pak` file. Exports assets into an editable format. Mainly useful for seeing animations in Blender without requiring 3DS Max. Extremely early WIP, so not all assets will extract correctly, if at all.

### _[[Noesis]](https://bit.ly/39gF7hX)_
> Used in tandem with a plugin to view and export assets to and from the raw RE Engine `.mesh` format.

### [[RE Engine Noesis Script & 3DS Max Wrapper]](https://github.com/alphazolam/fmt_RE_MESH-Noesis-Plugin)
> A Noesis plugin required to view and export raw RE Engine assets. The 3DS Max wrapper automates the process in 3DS Max.

### _[[Blender RE Engine Noesis Wrapper]](https://bit.ly/3Qg1bd1)_
> A Blender plugin similar to the 3DS Max wrapper to streamline the Noesis import export process in Blender.

## Installing Mods:
### _*****[[Fluffy's Mod Manager]](https://bit.ly/3NIcNDS)*****_
> Used to install and manage mods for RE Engine games.

## 3D Modeling:

**3DS Max:**

> [3DS Max](https://www.autodesk.com/products/3ds-max/overview?term=1-YEAR&tab=subscription) is a paid 3D modelling software by Autodesk. It is considered the industry standard and has a higher learning curve compared to other software such as Blender

### _[[3DS Max Script for .mesh Files]](https://github.com/alphazolam/RevilMax)_
> A plugin to directly import and export RE Engine `.mesh` files.

### _[[3DS Max Script for .motlist (Animation) Files]](https://www.mediafire.com/file/zwwwklm4ghjkfqz/motlist_tool_v0.85.rar/file)_
> Allows for importing, modification, and exporting of `.motlist` files.

### [[3DS Max Script for .mcol (Collision) Files]](https://bit.ly/3XiZxcR)
> Required for editing level collision data to make custom or modified environments.

### [[3DS Max .fbxskel Script]](https://residentevilmodding.boards.net/thread/13450/fbxskel-tool-maxscript)
> Used for editing `.mesh` skeletons in a variety of ways such as moving bone positions.


***
**Blender:**

> [Blender](https://bit.ly/3O4gUKe) is a free, open-source 3D modelling software. It is very easy to learn and use thanks to a wide variety of tutorials available online.

### _[[Blender RE Mesh Toolbox]](https://bit.ly/3AwftiF)_
> A plugin used to automate certain actions such as removing/adding bone numbers. Requires Blender 2.8 or later.

### _[[Blender Chain Tool]](https://github.com/alphazolam/RE-Chain-Editor)_
> Requires Noesis, the RE Engine Noesis Script, and the RE Mesh Toolbox. Used to create or edit `.chain` physics files in Blender 2.8 or later.

## Materials:
### _[[MDF Manager and Editor]](https://bit.ly/3xpNJum)_
> Used to simply and easily edit Material Definition Files (`.mdf`) for RE Engine games.

### _[[Material Swapper]](https://bit.ly/3mHWzyR)_
> Allows for simply swapping materials between RE Engine games. Not all `.mmtr` files are compatible with DMC5.

## Visual Effects:
### _[[EFX Color Editor]](https://infernalwarks.boards.net/thread/260/tool-efx-color-editor)_
> A tool to change the color of various effects.

### _[[EFX Swapper]](https://bit.ly/3i8JEGV)_
> Swaps data between two `.efx` files.

## Text:
### _[[Message Tool]](https://bit.ly/3zwFQGh)_
> Can convert `.msg` files an editable `.txt` file that can be converted back into `.msg` and put in the game.

### _[[Font Tool]](https://bit.ly/3Qfjqze)_
> Replaces the game fonts with an imported font.

## Audio:
### _[[Ringing Bloom]](https://bit.ly/3xjXScd)_
> Imports and exports the `.pck` and `.bnk` audio files to editable `.wem` files. Used for editing sound effects, voice lines.

### _[[Fusion Tools]](https://bit.ly/3O8iHxR)_
> Functions similarly to Ringing Bloom but is more robust. Mainly useful for converting `.wem` files to `.wav` and for editing music & music loop points, music length, and music transitions/fades.

## Hex Editor Templates:

> [010 Editor](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiU-uCD8vz-AhUBpokEHXkuDaUQjBB6BAgIEAE&url=https%3A%2F%2Fwww.sweetscape.com%2Fdownload%2F010editor%2F&usg=AOvVaw3FTnSLt1txXbT7Rgy5lr7-) is an in depth hex editor. It is currently used to modify various proprietary files for more complex and robust mods.

### _[[MDF Template]](https://bit.ly/3oKpuU1)_
### _[[RSZ Template]](https://bit.ly/3O8FppD)_
>Compatible with multiple file formats: `.scn`, `.pfb`, `.rcol`, `.user`, `.bhvt`, `.motfsm`, `.fsmv2`
### _[[MESH Template]](https://bit.ly/3NPgB6n)_
### _[[TML/CLIP Template]](https://bit.ly/3OaOYnY)_
### _[[CHAIN Template]](https://bit.ly/3mCAyl1)_
### _[[GUI Template]](https://bit.ly/3mAUTqV)_
### _[[MOTLIST Template]](https://bit.ly/3tv0VNC)_
### _[[EFX Template]](https://bit.ly/3JoaNiG)_
### _[[EFX Template]](https://bit.ly/3JoaNiG)_

## Additional Tools and Resources:
### _[[RE Framework]](https://bit.ly/3OvloLk)_
> Used to install and create a variety of `.lua` scripts to modify various aspects of the game.

### _[[EMV Engine]](https://bit.ly/3BsWRlH)_
> Requires RE FRamework. Serves a variety of functions including but not limited to: 
> * Viewing animations via the gallery, viewing and edited loaded files within any given area
> * Spawning enemies and game objects
> * Viewing chain physics in real time in the game
> * Viewing and editing `.rsz` files in the game, viewing and editing
> * Viewing, swapping, and editing material data in the game in real time.
> * Posing models
> * Viewing various actions & creating an executable sequence of actions (similar to a TAS)

### _[[Backup Denuvo-less DMC5 .exe Files from Previous Updates]](https://infernalwarks.boards.net/thread/127/backup-tutorial-devil-cry-exe)
> Used for downpatching the game. Useful for using old mods that were never updated to work with newer game versions.


### _[[Backup Character, Voice, Weapon, and Enemy Files]](https://infernalwarks.boards.net/thread/54/resources-character-voice-weapon-enemy)_

### _[[.chain Files from Other RE Engine Games]](https://infernalwarks.boards.net/thread/621/resources-chain-files-engine-games)_

### _[[.mdf and .mmtr Files from other RE Engine Games That are Compatible with DMC5]](https://infernalwarks.boards.net/thread/547/backup-files-resources-materials-engine)_

### _[[Material with a Psuedo-Cel-Shaded Effect for Anime/Cartoon Models]](https://bit.ly/3M8WmRi)_

### _[[Models from Other Games]](https://bit.ly/2H5DuRu)_

